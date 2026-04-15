# Rook-Ceph Runbook — octo-test05

Rook-Ceph v1.19.x on RKE2 (Rancher-managed), Hetzner Cloud.
Split-namespace install: operator in `rook-ceph`, cluster in `rook-ceph-cluster`.

---

## Goals

| Feature | Detail |
|---|---|
| Block storage | `rook-ceph-block` StorageClass, RBD, replicated 3x, default SC |
| S3 object storage | `s3-store` RGW, 2 gateway instances, replicated 3x, HTTP port 80 |
| Ceph Dashboard | Enabled with SSL, exposed via nginx Ingress at `http://rook.octo-test05` |

---

## Cluster Topology

| Node | Role | OSD device | Private IP | Public IP |
|---|---|---|---|---|
| octo-test05-01 | control-plane | — | 10.10.1.11 | 23.88.38.43 |
| octo-test05-02 | worker + MON/MGR | /dev/sdb | 10.10.1.12 | 23.88.46.181 |
| octo-test05-03 | worker + MON/MGR | /dev/sdb | 10.10.1.13 | 23.88.32.192 |
| octo-test05-04 | worker | /dev/sdb | 10.10.1.14 | 23.88.32.202 |

- 3 MONs (one per worker node, quorum-safe)
- 2 MGRs (active/standby)
- 3 OSDs (one per worker node, `failureDomain: host`)
- Disks must be raw, unformatted, unmounted — Rook initialises them
- Kubeconfig: `/home/ebradley/kubeconfigs/octo-test05`
- All `kubectl`/`helm` commands must be prefixed: `KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05`

---

## Prerequisites

### 1. Hetzner private network (REQUIRED before Rook install)

Flannel VXLAN (UDP 8472) is blocked between Hetzner nodes on public IPs.
Cross-node pod networking silently fails without this fix — MONs will never reach quorum.

**Steps:**

1. In Hetzner Cloud console: create a private network, attach all nodes.
   Nodes get a new interface (`enp7s0`) with IPs `10.10.1.11–14`.

2. Create a `HelmChartConfig` in `kube-system` to lock Canal to the private interface:

```bash
kubectl apply -f - <<'EOF'
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-canal
  namespace: kube-system
spec:
  valuesContent: |-
    flannel:
      iface: "enp7s0"
    calico:
      vethuMTU: 1400
EOF
```

   `flannel.iface` maps to `canal_iface` in the Canal ConfigMap.
   MTU is 1400 because `enp7s0` has MTU 1450 and VXLAN adds 50 bytes of overhead.
   This survives RKE2/Rancher upgrades — do NOT patch the ConfigMap directly.

3. Restart Canal DaemonSet to apply immediately:

```bash
kubectl -n kube-system rollout restart daemonset rke2-canal
kubectl -n kube-system rollout status daemonset rke2-canal
```

4. Verify cross-node connectivity:

```bash
# Schedule a pod on each node and ping between them
kubectl run nettest --image=busybox --overrides='{"spec":{"nodeName":"octo-test05-02"}}' -- sleep 3600
# From pod on -02, ping pod on -03 — should succeed within 1s
```

### 2. Raw disks

Each worker node (`02`, `03`, `04`) must have `/dev/sdb` with no filesystem and no partition table.
Check with: `lsblk -f /dev/sdb` — output must show no FSTYPE.
Wipe if needed: `wipefs -a /dev/sdb && sgdisk --zap-all /dev/sdb`

### 3. Helm repo

```bash
helm repo add rook-release https://charts.rook.io/release
helm repo update
```

---

## Step 1 — Install the Rook Operator

Installs the operator, CRDs, and CSI drivers into `rook-ceph`.

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm upgrade --install rook-ceph rook-release/rook-ceph \
  --namespace rook-ceph \
  --create-namespace \
  --version v1.19.3 \
  -f values-operator.yaml
```

**Verify:**

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph rollout status deploy/rook-ceph-operator

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph get pods
```

Wait until `rook-ceph-operator` is `Running` before proceeding.

---

## Step 2 — Install the Ceph Cluster

Deploys CephCluster, MONs, MGRs, OSDs, block pool, StorageClass, object store, and dashboard ingress.

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm upgrade --install rook-ceph-cluster rook-release/rook-ceph-cluster \
  --namespace rook-ceph-cluster \
  --create-namespace \
  --version v1.19.3 \
  -f values-cluster.yaml
```

**Monitor progress (takes 5–15 min):**

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get cephcluster -w
# Wait for HEALTH: HEALTH_OK

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get pods
# Expect: mon-a/d/e, mgr-a/b, osd-0/1/2, rgw x2
```

---

## Step 3 — Create the S3 user (MANUAL — not managed by Helm)

> **Why manual?** The `CephObjectStoreUser` CR is applied by Helm before the object store is
> fully Ready. If the object store is in any non-Ready state at deploy time, Rook silently skips
> user creation and Helm marks it as applied. The user must be created (or re-created) manually.

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl apply -f - <<'EOF'
apiVersion: ceph.rook.io/v1
kind: CephObjectStoreUser
metadata:
  name: s3-user
  namespace: rook-ceph-cluster
spec:
  store: s3-store
  displayName: "s3-user"
EOF
```

Wait for the user secret to appear:

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get secret rook-ceph-object-user-s3-store-s3-user
```

> If you delete the secret or the CR, re-run the `kubectl apply` above.
> `helm upgrade` will not touch this resource (it is outside the Helm release).

---

## Step 4 — Verify block storage

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl get storageclass rook-ceph-block
# Should show: PROVISIONER rook-ceph.rbd.csi.ceph.com, marked (default)

# Smoke test
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: rook-test-pvc
spec:
  storageClassName: rook-ceph-block
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
EOF

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl get pvc rook-test-pvc
# STATUS must reach: Bound

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl delete pvc rook-test-pvc
```

> RBD only supports `ReadWriteOnce`. `ReadWriteMany` requires CephFS (not installed here).

---

## Step 5 — Verify S3 object storage

**Check RGW pods:**

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get cephobjectstore s3-store

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get pods -l app=rook-ceph-rgw
# Expect 2 pods Running
```

**Retrieve credentials:**

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get secret rook-ceph-object-user-s3-store-s3-user \
  -o jsonpath='{.data.AccessKey}' | base64 -d

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get secret rook-ceph-object-user-s3-store-s3-user \
  -o jsonpath='{.data.SecretKey}' | base64 -d
```

**RGW endpoint (cluster-internal):**

```
http://rook-ceph-rgw-s3-store.rook-ceph-cluster.svc:80
```

**Smoke test with AWS CLI:**

```bash
export AWS_ACCESS_KEY_ID=<AccessKey>
export AWS_SECRET_ACCESS_KEY=<SecretKey>
export RGW=http://rook-ceph-rgw-s3-store.rook-ceph-cluster.svc:80

aws s3 mb s3://test-bucket --endpoint-url $RGW --no-verify-ssl
echo "hello" | aws s3 cp - s3://test-bucket/hello.txt --endpoint-url $RGW
aws s3 ls s3://test-bucket --endpoint-url $RGW
aws s3 rb s3://test-bucket --force --endpoint-url $RGW
```

---

## Step 6 — Ceph Dashboard

The dashboard is exposed via the nginx Ingress installed with the cluster Helm chart.

**Access:**

Add to `/etc/hosts` on your workstation (any worker node IP works):

```
23.88.46.181  rook.octo-test05
```

Open: `http://rook.octo-test05`

**Get the admin password:**

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get secret rook-ceph-dashboard-password \
  -o jsonpath='{.data.password}' | base64 -d && echo
```

Username: `admin`

**Alternatively — port-forward (no DNS required):**

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster port-forward svc/rook-ceph-mgr-dashboard 8443:8443
# Open: https://localhost:8443  (accept self-signed cert warning)
```

---

## Known Issues and Fixes

### 1. Cross-node pod networking broken (VXLAN blocked)

**Symptom:** MON canary pods schedule but never communicate; MONs stay in Init or CrashLoop; cluster never reaches quorum.

**Root cause:** Flannel VXLAN uses UDP 8472 between nodes. Hetzner's network blocks this on public IPs. Nodes only had public IPs (`23.88.x.x`) before the private network was added.

**Fix:** Create Hetzner private network → nodes get `enp7s0` at `10.10.1.x`. Lock Canal to this interface via `HelmChartConfig/rke2-canal` (see Prerequisites). Direct ConfigMap edits are overwritten by Helm reconcile — only the HelmChartConfig is durable.

---

### 2. MON operator stuck after networking fix

**Symptom:** After Canal restarts with the correct interface, the operator still cannot recover MON quorum because its `rook-ceph-mon-endpoints` ConfigMap only knew about the original MON (a), not d and e.

**Fix:** Patch the ConfigMap to register MONs d and e with their service IPs and node mappings, then restart the operator:

```bash
# Get current service IPs for mon-d and mon-e
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster get svc | grep rook-ceph-mon

# Patch the endpoints ConfigMap (example — use actual IPs from above)
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster edit configmap rook-ceph-mon-endpoints
# Update "data.mapping" to include all 3 MONs with node and IP

# Restart operator to pick up the new state
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph rollout restart deploy/rook-ceph-operator
```

---

### 3. S3 object store in Failure — TLS cert not provided

**Symptom:** `cephobjectstore s3-store` stays in `Failure` state. RGW pods crash with SSL certificate errors.

**Root cause:** `values-cluster.yaml` originally had `securePort: 443` and `ssl: true` in the gateway spec. Rook requires an actual TLS certificate secret for this — an empty `sslCertificateRef` causes failure.

**Fix:** Remove `securePort` from the gateway spec. RGW runs HTTP-only on port 80. The `values-cluster.yaml` in this repo already reflects this fix.

If already deployed with the broken config, patch live:

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl -n rook-ceph-cluster patch cephobjectstore s3-store --type=merge \
  -p '{"spec":{"gateway":{"securePort":0}}}'
```

---

### 4. StorageClass CSI secret namespace mismatch

**Symptom:** PVCs stay in `Pending`. CSI provisioner logs show: `secret not found in namespace rook-ceph`.

**Root cause:** In a split-namespace install, the CSI secrets (`rook-csi-rbd-provisioner`, `rook-csi-rbd-node`) are created in the **cluster** namespace (`rook-ceph-cluster`), not the operator namespace (`rook-ceph`). The default chart values point to `rook-ceph`.

**Fix:** All three CSI secret namespace references in `values-cluster.yaml` must be `rook-ceph-cluster`:

```yaml
csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph-cluster
csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph-cluster
csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph-cluster
```

The StorageClass is immutable, so if it was deployed with the wrong namespaces it must be deleted and recreated:

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
kubectl delete storageclass rook-ceph-block

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm upgrade rook-ceph-cluster rook-release/rook-ceph-cluster \
  --namespace rook-ceph-cluster \
  --version v1.19.3 \
  -f values-cluster.yaml
```

---

### 5. Helm upgrade conflict — healthCheck / storage.nodes fields

**Symptom:** `helm upgrade` fails with `field is immutable` or ownership conflict on `healthCheck.*` or `storage.nodes`.

**Cause:** The Rook operator owns these fields via server-side apply. Helm cannot overwrite them.

**Options:**

```bash
# Option A: force Helm to take ownership
helm upgrade rook-ceph-cluster rook-release/rook-ceph-cluster \
  --namespace rook-ceph-cluster \
  -f values-cluster.yaml \
  --force

# Option B: patch directly (e.g. disable MGR liveness probe to stop /dev errors)
kubectl -n rook-ceph-cluster patch cephcluster rook-ceph-cluster --type=merge \
  -p '{"spec":{"healthCheck":{"livenessProbe":{"mgr":{"disabled":true}}}}}'
```

---

### 6. Dashboard nginx server-snippet annotation blocked

**Symptom:** `helm upgrade` fails with: `nginx.ingress.kubernetes.io/server-snippet annotation cannot be used. Snippet directives are disabled`.

**Cause:** RKE2's built-in ingress-nginx disables snippet annotations by default as a security policy.

**Fix:** Use `nginx.ingress.kubernetes.io/proxy-ssl-verify: "off"` instead. This annotation works without snippets and disables backend SSL certificate verification for the self-signed dashboard cert. The `values-cluster.yaml` in this repo already uses this.

---

## Upgrade

```bash
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm upgrade rook-ceph rook-release/rook-ceph \
  --namespace rook-ceph \
  --version <new-version> \
  -f values-operator.yaml

KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm upgrade rook-ceph-cluster rook-release/rook-ceph-cluster \
  --namespace rook-ceph-cluster \
  --version <new-version> \
  -f values-cluster.yaml
```

Check the [Rook upgrade guide](https://rook.io/docs/rook/latest/Upgrade/rook-upgrade/) before bumping major versions — MON counts and OSD schema changes can require manual steps.

---

## Rollback / Teardown

```bash
# Remove cluster (leaves PVs intact by default)
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm uninstall rook-ceph-cluster -n rook-ceph-cluster

# Remove operator and CRDs
KUBECONFIG=/home/ebradley/kubeconfigs/octo-test05 \
helm uninstall rook-ceph -n rook-ceph

# DESTRUCTIVE: wipe OSD data dir on each worker node
# sudo rm -rf /var/lib/rook
# sudo wipefs -a /dev/sdb
```

---

## File Reference

| File | Purpose |
|---|---|
| `values-operator.yaml` | Rook operator Helm values — installed into `rook-ceph` |
| `values-cluster.yaml` | Cluster, pools, StorageClass, S3, dashboard ingress — installed into `rook-ceph-cluster` |
| `PLAN.md` | This runbook |
