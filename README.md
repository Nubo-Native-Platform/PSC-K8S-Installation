# PSC - K8S-Installation

> Part of **[Nubo Native Platform (NNP)](https://github.com/orgs/Nubo-Native-Platform/repositories)** ·
> Area: **Platform Setup & Configuration (PSC)** · License: **Apache-2.0**

Kubernetes installation and lifecycle tooling for the Nubo Native Platform.
A simple, self-contained toolkit to **install, grow, upgrade, and tear down**
production-style Kubernetes clusters on your own Linux servers — built on
**kubeadm + containerd**. 

It gives you two ways to work:

| | Setup | You run it from | Best for |
|---|-------|-----------------|----------|
| A | **Orchestrated** — `deploy.sh` + `inventory.conf` | your laptop | describe the whole cluster in one file; it SSHes to every node for you (Ansible-style) |
| B | **One-liner** — `k8s.sh` | each node | `curl \| sudo bash`; great for public hosting |

Both use the **same engine** (`k8s.sh`), so you can mix them.

---

## Quickstart (easy mode — new to Kubernetes?)

Three steps. Copy the inventory, add your servers + S3 details, run one command.
Backups and disaster recovery are set up for you; there's **nothing to memorize**.

```bash
# 1. describe your cluster (copy the sample, edit IPs + S3 creds; keep it private)
cp prod1-cluster.conf prod1-cluster.local.conf
#    edit prod1-cluster.local.conf: node IPs, and add VELERO_BUCKET / AWS_REGION /
#    AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY for backups.

# 2. build everything (cluster + storage + daily S3 backups + DR bundle)
./deploy.sh -i prod1-cluster.local.conf check     # verify it can reach your servers
./deploy.sh -i prod1-cluster.local.conf           # build it all

# 3. that's it. Your kubeconfig is saved locally as ./kubeconfig
KUBECONFIG=./kubeconfig kubectl get nodes
```

**Backups** run daily to S3 automatically (Velero + NFS + OpenBao), keeping the
newest 4. **To recover after losing everything**, you only need your **AWS login**:

```bash
# list what you can restore
./deploy.sh -i prod1-cluster.local.conf backups
# rebuild fresh servers, run step 2 again, then restore your apps:
./deploy.sh -i prod1-cluster.local.conf restore <backup-name>
```

The recovery keys are stored for you in S3 (`dr-bundle/`). **Advanced users** who
want those keys passphrase-encrypted (so a bucket read can't expose them) set
`DR_ENCRYPT=true` — see [Backups to S3](#backups-to-s3-velero--raw-nfs-sync) and
[docs/DISASTER-RECOVERY.md](docs/DISASTER-RECOVERY.md). Everything below is the
detailed/advanced reference.

---

## Table of contents
- [What this can do](#what-this-can-do)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Orchestrated setup (recommended)](#orchestrated-setup-recommended)
- [One-liner setup](#one-liner-setup)
- [Choosing the Kubernetes version](#choosing-the-kubernetes-version)
- [Single vs multi-master (HA)](#single-vs-multi-master-ha)
- [Adding worker nodes later](#adding-worker-nodes-later)
- [Storage (Longhorn or NFS)](#storage-longhorn-or-nfs)
- [Load balancer for HA (control-plane endpoint)](#load-balancer-for-ha-control-plane-endpoint)
- [Knative (Serving + Eventing) on Istio](#knative-serving--eventing-on-istio)
- [Argo CD (GitOps)](#argo-cd-gitops)
- [OpenBao (secret manager)](#openbao-secret-manager)
- [Namespace isolation (Istio)](#namespace-isolation-istio)
- [Backups to S3 (Velero + raw NFS sync)](#backups-to-s3-velero--raw-nfs-sync)
- [Upgrading](#upgrading)
- [Tear down / reset](#tear-down--reset)
- [Configuration reference](#configuration-reference)
- [File map](#file-map)
- [Troubleshooting](#troubleshooting)
- [Security notes](#security-notes)
- [FAQ](#faq)

---

## What this can do

- **Install the latest Kubernetes** — `K8S_MINOR=latest` auto-detects the
  newest stable release from upstream at install time (no need to edit anything).
- **Choose the version** — or pin a minor track (e.g. `1.36`) and optionally
  an exact patch (e.g. `1.37.0`) for reproducible builds.
- **Upgrade** an existing cluster to a newer version, control-plane-first,
  draining workers automatically (one command for the whole cluster).
- **Single-master or multi-master (HA)** — automatically decided by how many
  masters you list.
- **Easily join worker nodes** — the installer prints a ready-to-paste join
  command; or the orchestrator joins them all for you.
- **Pre-installs everything Kubernetes needs** — container runtime
  (containerd, correctly configured), kernel modules, sysctl networking, swap
  off, raised inotify limits (so logs show and pods stay Ready under load), CNI
  network plugin (Flannel or Calico), and iSCSI/NFS clients.
- **Storage class out of the box** — choose **Longhorn** (distributed
  replicated block storage on the nodes) or **NFS** (dynamic PVCs from an
  external NFS server) and it's set as the default `StorageClass`.
- **Tear down** a cluster cleanly (`kubeadm reset` on every node).
- **One inventory file** holds node roles (master1, master2, worker1 …) and
  SSH details, so you never SSH manually.

### What it does **not** do (by design, to stay simple)
- Provision the servers/VMs themselves (bring your own Linux hosts).
- Set up an external load balancer or VIP for you — for HA you point it at a
  VIP/LB you provide (keepalived, HAProxy, cloud LB, etc.).
- Skip Kubernetes' rules: upgrades go **one minor at a time**.

---

## How it works

Everything is driven by one engine script, **`k8s.sh`**, which exposes small
subcommands:

| Subcommand | What it does |
|------------|--------------|
| `init` | prepares the node, runs `kubeadm init`, installs the CNI, prints join commands |
| `join` | prepares the node and joins it to the cluster (worker or extra master) |
| `token` | prints a fresh join command (run on a master) |
| `storage` | installs storage (Longhorn or NFS) + sets the default StorageClass |
| `upgrade <ver> <role>` | upgrades this node (`first-master` / `master` / `worker`) |

The orchestrator **`deploy.sh`** simply reads `inventory.conf` and runs those
subcommands on the right nodes over SSH, in the right order.

```
                 inventory.conf  (roles + SSH)
                        │
      your laptop ──►  deploy.sh
                        │  scp k8s.sh + ssh
        ┌───────────────┼───────────────┬───────────────┐
        ▼               ▼               ▼               ▼
     master1         master2         worker1         worker2
   k8s.sh init     k8s.sh join     k8s.sh join     k8s.sh join
```

---

## Requirements

**Nodes (each server):**
- A Linux distro using `apt` or `dnf` (see the OS support box below).
- 2 CPU / 2 GB RAM minimum per node (more for real workloads).
- A user with `sudo`, `curl` available, and network access to each other.
- Unique hostname per node; time in sync (NTP).

### OS support

| OS | Package manager | Status |
|----|-----------------|--------|
| **Ubuntu 26.04 LTS** | apt | **Tested** — full HA + NFS build validated on a live 3-master + 5-worker cluster |
| Ubuntu 22.04 / 24.04 LTS | apt | Not tested — expected to work (same apt path) |
| Debian 12 / 13 | apt | Not tested — expected to work (same apt path) |
| RHEL / Rocky / AlmaLinux 9 | dnf | Not tested — expected to work (dnf path present) |

> **Only Ubuntu 26.04 has been verified end-to-end.** The other rows use the
> same apt/dnf logic and should work, but haven't been run here — treat them as
> best-effort until validated. Reports/PRs confirming other distros are welcome.

**For the orchestrated setup, also on your laptop:**
- `bash`, `ssh`, `scp` (Linux, macOS, WSL, or Git Bash — **not** native
  PowerShell).
- SSH access to every node with password-less `sudo`. Either set up keys
  yourself (`ssh-copy-id`), or let `deploy.sh` bootstrap it from passwords in the
  inventory (see [SSH bootstrap](#ssh-bootstrap-fully-automated) below) — that
  needs `sshpass` (Linux/mac/WSL) or PuTTY `plink` (Windows).

### SSH bootstrap (fully automated)

To make the whole thing a single command with nothing set up by hand, put a
password as the optional **3rd column** on each node line, and
`LB_PASSWORD`/`NFS_PASSWORD` in `[settings]`:
```ini
[masters]
master1  10.0.0.11  s3cret-pw
[workers]
worker1  10.0.0.21  s3cret-pw
```
`deploy.sh` installs your SSH public key and passwordless sudo on every host
first (`BOOTSTRAP=auto` runs it whenever any password is present), then provisions
and builds. Run just this phase with `./deploy.sh bootstrap`.

> **Never commit passwords.** Keep them in a private inventory — `*.local.conf`
> and `secrets.conf` are git-ignored. Copy the example, add passwords to the copy,
> and deploy with `-i your.local.conf`. Prefer key-based auth for anything
> long-lived; the password column is only used for this one-time bootstrap.

---

## Orchestrated setup (recommended)

Run the entire cluster build from one machine. **You never SSH manually.**

### 1. Describe the cluster — [`inventory.conf`](inventory.conf)
```ini
[settings]
K8S_MINOR=latest               # "latest" = newest stable (auto-detected), or pin e.g. 1.37
K8S_PATCH=                     # empty = latest patch, or pin e.g. 1.37.0
CNI=flannel                    # flannel | calico
CONTROL_PLANE_ENDPOINT=        # only for HA: VIP/LB, e.g. 10.0.0.10:6443

POD_CIDR=10.244.0.0/16

STORAGE=longhorn               # longhorn | nfs | none
# NFS_SERVER=10.0.0.30         # required when STORAGE=nfs
# NFS_PATH=/srv/nfs/k8s
# NFS_SC_NAME=nfs-client

SSH_USER=ubuntu                # login user (needs sudo)
SSH_KEY=~/.ssh/id_rsa          # private key (blank = agent/password)
SSH_PORT=22

[masters]
master1  10.0.0.11
# master2  10.0.0.12           # add a 2nd/3rd master => HA auto-enabled
# master3  10.0.0.13

[workers]
worker1  10.0.0.21
worker2  10.0.0.22
```

### 2. Deploy
```bash
./deploy.sh check          # test SSH + sudo on every node (do this first)
./deploy.sh                # build the ENTIRE cluster + storage
```

**One-shot, including the LB and NFS server.** For HA you need a control-plane
load balancer, and for NFS storage you need an NFS server. Rather than preparing
those by hand, declare them in the inventory and `deploy.sh` sets them up first,
then builds the cluster — all from the single `./deploy.sh` command:
```ini
LB_HOST=192.168.18.51      # auto-install HAProxy here; endpoint = LB_HOST:6443
LB_SSH_USER=debian         # if the LB host uses a different SSH user
STORAGE=nfs
NFS_SERVER=192.168.18.69
NFS_SETUP=true             # auto-install the NFS server on NFS_SERVER
NFS_CIDR=192.168.18.0/24
```
(You can also run just the infra step with `./deploy.sh provision`.) See the
ready-made [`prod1-cluster.conf`](prod1-cluster.conf) for a full 3-master +
5-worker + NFS example.

`deploy.sh` will: prep every node → `kubeadm init` the first master → install
the CNI → collect join tokens → join the other masters and all workers →
install storage (Longhorn or NFS) → print `kubectl get nodes` → **fetch the
admin kubeconfig to `./kubeconfig`** on your machine (unless
`FETCH_KUBECONFIG=false`).

Use it right away:
```bash
export KUBECONFIG="$PWD/kubeconfig"
kubectl get nodes
```
Re-fetch it any time with `./deploy.sh kubeconfig`. (It contains cluster-admin
credentials and is git-ignored — keep it safe.)

### 3. Other actions
```bash
./deploy.sh -i staging.conf     # use a different inventory file
./deploy.sh bootstrap           # install SSH keys + passwordless sudo (from passwords)
./deploy.sh provision           # set up the LB and/or NFS server only
./deploy.sh add-worker w6 IP    # join ONE new worker to the existing cluster
./deploy.sh remove-worker NODE  # drain + remove a worker from the cluster
./deploy.sh storage             # (re)install storage only
./deploy.sh metrics             # install metrics-server (HPA + kubectl top)
./deploy.sh vpa                 # install the Vertical Pod Autoscaler
./deploy.sh prometheus          # install Prometheus (no Grafana)
./deploy.sh velero              # install Velero, back up cluster + PV data to S3
./deploy.sh nfs-s3-sync         # CronJob: sync the raw NFS export to S3
./deploy.sh backup-alerts       # Prometheus alerts if backups stop succeeding
./deploy.sh knative             # install Knative (Serving/Eventing) on Istio
./deploy.sh argocd              # install Argo CD (GitOps)
./deploy.sh openbao             # install OpenBao (HA Raft secret manager)
./deploy.sh ns-isolation isolate my-ns          # isolate a namespace (Istio; works on Flannel)
./deploy.sh ns-isolation allow my-ns other-ns   # let an isolated namespace reach another one
./deploy.sh kubeconfig          # fetch admin kubeconfig to ./kubeconfig
./deploy.sh upgrade 1.37.0      # rolling upgrade the whole cluster
./deploy.sh reset               # tear the cluster down
```

---

## One-liner setup

For per-node installs or when you host `k8s.sh` at a public URL. Edit the
`SELF_URL=` line near the bottom of `k8s.sh` to your hosting URL first.

```bash
# 1) First master — installs control plane + CNI, prints the worker join line
curl -sfL https://YOUR_HOST/k8s.sh | sudo bash -s -- init

# 2) Each worker — paste the JOIN=... the master printed
curl -sfL https://YOUR_HOST/k8s.sh | sudo JOIN="kubeadm join ..." bash -s -- join

# 3) Storage — once, on a master
curl -sfL https://YOUR_HOST/k8s.sh | sudo bash -s -- storage
```

Configure with env vars (no files to edit):
```bash
curl -sfL https://YOUR_HOST/k8s.sh | sudo \
  K8S_MINOR=latest CNI=calico HA_MODE=multi \
  CONTROL_PLANE_ENDPOINT=10.0.0.10:6443 \
  bash -s -- init
```

There is also a **numbered modular version** in [`scripts/`](scripts/) (one
file per step with a shared `config/cluster.env`) if you prefer editable,
separate scripts over a single file.

---

## Choosing the Kubernetes version

| Goal | Set |
|------|-----|
| **Absolute latest stable** (auto) | `K8S_MINOR=latest`, `K8S_PATCH=` (empty) |
| Latest patch on a chosen minor | `K8S_MINOR=1.36`, `K8S_PATCH=` (empty) |
| Exact pinned version | `K8S_MINOR=1.37`, `K8S_PATCH=1.37.0` |
| A different minor | change `K8S_MINOR` (e.g. `1.35`) |

With `K8S_MINOR=latest`, the installer reads
`https://dl.k8s.io/release/stable.txt` at install time and installs whatever the
newest stable minor is (e.g. `v1.37.0` → the `1.37` track). The orchestrator
resolves it **once** on your machine so every node gets the same version. Pin a
minor for reproducible builds or air-gapped mirrors.

List what's installable:
```bash
./scripts/list-versions.sh          # patches on the configured minor
./scripts/list-versions.sh 1.30     # any minor track
```

---

## Single vs multi-master (HA)

**It is automatic in the orchestrated setup** — decided by how many masters you
list in `inventory.conf`:

- **1 master** → single control plane (simplest; fine for dev/small prod).
- **2+ masters** → HA (stacked etcd). You must set `CONTROL_PLANE_ENDPOINT` to
  a **VIP or load balancer** that fronts all masters (keepalived, HAProxy, or a
  cloud L4 LB). This is the standard kubeadm HA requirement. If you don't have
  one, [`scripts/lb-haproxy-setup.sh`](scripts/lb-haproxy-setup.sh) stands up
  HAProxy on a spare host in one command (see the next section).

In the one-liner setup, choose it explicitly with `HA_MODE=single|multi`.

> HA needs an **odd** number of masters (1, 3, 5) so etcd can keep quorum.

**Masters run control-plane components only.** kubeadm taints every control-plane
node with `node-role.kubernetes.io/control-plane:NoSchedule`, so the scheduler
keeps your application pods off the masters — they land on the workers. Only
required system pods that tolerate the taint (etcd, API server, controller
manager, scheduler, kube-proxy, and the CNI DaemonSet) run on masters. Don't add
a blanket toleration for that taint to app workloads if you want to preserve
this separation.
> **3 masters is the typical HA size** and is what the bundled
> [`prod1-cluster.conf`](prod1-cluster.conf) example uses (3 masters + 5 workers).

---

## Load balancer for HA (control-plane endpoint)

With 2+ masters, kubeadm requires a single, stable address that fronts all
control-plane nodes' `:6443`. Every node and every `kubectl` talks to this one
endpoint, and it must keep working if a master goes down.

**Quick option (lab/test) — HAProxy on a dedicated proxy host** (not a master,
and not the NFS/file server — keep roles separate):
```bash
# on the proxy host (must NOT be one of the masters):
sudo ./scripts/lb-haproxy-setup.sh 192.168.18.61 192.168.18.62 192.168.18.63
# it prints the endpoint, e.g. 192.168.18.51:6443
```
Then set that in your inventory before deploying:
```ini
CONTROL_PLANE_ENDPOINT=192.168.18.51:6443
```
> Backends show **DOWN** until the first master finishes `kubeadm init` — that's
> expected. A single HAProxy host is itself a single point of failure.

**Production option — keepalived VIP + HAProxy on 2+ hosts.** Run HAProxy on
multiple hosts and share a floating **virtual IP** with keepalived, then point
`CONTROL_PLANE_ENDPOINT` at the VIP. This removes the LB as a single point of
failure. (Cloud users: use a managed L4 load balancer instead.)

---

## Adding worker nodes later

You can grow the cluster any time. Do **not** re-run the full `./deploy.sh` to add
a node — that re-runs `kubeadm init` on the first master. Use the targeted
`add-worker` action, which only touches the new node.

**Orchestrated (recommended):** from your machine, one command per new node:
```bash
./deploy.sh add-worker worker6 10.0.0.26            # key-based access already set up
./deploy.sh add-worker worker6 10.0.0.26 's3cret'   # or bootstrap it with a password
```
It mints a fresh join token on the first master, preps the new node (containerd,
kube tools, NFS client), and joins it as a worker. Optionally also add the node
under `[workers]` in your inventory to keep the file accurate for future
upgrades. Extra nodes automatically get NFS storage (they mount the same NFS
StorageClass) — no storage step needed.

**Manual / one-liner:** join tokens expire after ~24h, so mint a fresh one on a
master:
```bash
sudo bash k8s.sh token           # prints  JOIN="kubeadm join ..."
```
Then on the new worker:
```bash
curl -sfL https://YOUR_HOST/k8s.sh | sudo JOIN="kubeadm join ..." bash -s -- join
```

> Adding an extra **control-plane** node (master) is also possible but needs the
> upload-certs certificate key and your LB to include it; that's an advanced,
> less-common operation — open an issue if you need a scripted path for it.

### Removing a worker

To retire a node safely (evict its pods first, then remove it):
```bash
./deploy.sh remove-worker <node-name>          # drain + delete from the cluster
./deploy.sh remove-worker <node-name> 10.0.0.26 # also 'kubeadm reset' the machine
```
`<node-name>` is the Kubernetes node name shown by `kubectl get nodes` (the
host's hostname, e.g. `prod1-k8s-worker6`). It cordons and drains the node
(`--ignore-daemonsets --delete-emptydir-data`), deletes it from the API, and —
if you pass the IP — resets kubeadm on the machine so it's clean for reuse. You
are asked to confirm by typing the node name.

> Any PVCs whose pods were on that node re-attach elsewhere automatically because
> the data lives on the NFS server, not the node.

---

## Storage (Longhorn or NFS)

Pick **one** backend with `STORAGE=longhorn | nfs | none`. Whichever you choose
is installed at the end of the build and set as the **default StorageClass**, so
a plain PVC just works. iSCSI + NFS clients are pre-installed on every node
during prep, so both backends are ready to go.

> Only one runs at a time. This project's test cluster uses **NFS**; Longhorn is
> documented and fully supported too — just set `STORAGE=longhorn`.

### Option A — Longhorn (distributed block storage)

Longhorn gives you dynamic, replicated block storage with a web UI — no cloud
disks and no separate storage server needed (data lives on the nodes).

- `STORAGE=longhorn` (orchestrated) or `sudo bash k8s.sh storage` with
  `STORAGE=longhorn` (default).
- Version via `LONGHORN_VERSION` (default `v1.10.0`).

Open the UI:
```bash
kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80
# then browse http://localhost:8080
```

### Option B — NFS (external NFS server)

Best when you already have (or want) a central file server. PVCs are dynamically
provisioned as subdirectories on one NFS export by the CNCF/SIG-Storage
[`nfs-subdir-external-provisioner`](https://github.com/kubernetes-sigs/nfs-subdir-external-provisioner).
No per-node disks are consumed — all data lives on the NFS server. (Note: NFS is
`ReadWriteMany`-capable but is a single point of failure unless the server
itself is made HA.)

**1) Prepare the NFS server** (run on the file server, e.g. `192.168.18.69`):
```bash
sudo NFS_CIDR=192.168.18.0/24 ./scripts/nfs-server-setup.sh
# installs nfs-kernel-server, creates /srv/nfs/k8s, exports it to the network,
# and opens the firewall.
```
> **Hardened export.** The export uses `root_squash,all_squash` (every client
> UID, including root, maps to `nobody`) and the export root is `0755` owned by
> `nobody` — so a compromised client can't act as root on the server and nothing
> is world-writable, while dynamic provisioning still works for root and
> non-root pods. It's also restricted to `NFS_CIDR`. Override with `NFS_OPTS`.

> **Accidental-deletion protection.** By default `NFS_ARCHIVE_ON_DELETE=true`, so
> deleting a PVC does **not** wipe its data — the provisioner renames the folder
> to `archived-<ns>-<pvc>-<pv>` on the NFS server, and you can restore it. Set it
> to `false` only if you want a PVC delete to hard-remove data. (This does not
> protect against deleting the whole NFS export — keep backups of the server, and
> use RBAC to limit who can delete PVCs.)
>
> To stop archives growing forever, a **retention CronJob** keeps only the last
> `NFS_ARCHIVE_RETENTION` archived copies **per PVC** (default 3) and prunes older
> ones on `NFS_ARCHIVE_PRUNE_SCHEDULE` (default daily) — so you always have a
> recovery window without unbounded storage. Set `NFS_ARCHIVE_RETENTION=0` to keep
> everything.

**2) Point the cluster at it.** Orchestrated — in your inventory:
```ini
STORAGE=nfs
NFS_SERVER=192.168.18.69
NFS_PATH=/srv/nfs/k8s
NFS_SC_NAME=nfs-client
```
then `./deploy.sh` (or `./deploy.sh storage` to (re)install storage only).

One-liner / per-node engine — on a master:
```bash
sudo STORAGE=nfs NFS_SERVER=192.168.18.69 NFS_PATH=/srv/nfs/k8s \
  bash k8s.sh storage
```
Modular scripts — on a master:
```bash
sudo NFS_SERVER=192.168.18.69 NFS_PATH=/srv/nfs/k8s ./scripts/04b-storage-nfs.sh
```

### Quick test (either backend)

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: test-pvc }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 1Gi } }
EOF
kubectl get pvc test-pvc      # should become Bound (uses the default StorageClass)
```

---

## Knative (Serving + Eventing) on Istio

Run serverless, request-driven workloads (scale-to-zero autoscaling) with
[Knative](https://knative.dev), using **Istio** as the networking layer — which
also gives you a working **service mesh with sidecar injection**.

Install it (from your machine, after the cluster is up):
```bash
./deploy.sh knative            # or set KNATIVE=true in the inventory to include it in install
```
This installs Istio (`istioctl`), sets the ingress gateway to **NodePort**,
installs Knative Serving + the `net-istio` layer, enables Istio sidecar injection
on `knative-serving` (PERMISSIVE mTLS), points the domain at
`<KNATIVE_DOMAIN_IP>.sslip.io` (Magic DNS), and — with `KNATIVE_EVENTING=true` —
installs Knative Eventing (brokers, triggers, in-memory channel). Versions are
pinned (`ISTIO_VERSION`, `KNATIVE_VERSION`).

Deploy a service and call it through the gateway NodePort:
```bash
kubectl apply -f - <<'EOF'
apiVersion: serving.knative.dev/v1
kind: Service
metadata: { name: hello }
spec:
  template:
    spec:
      containers:
        - image: gcr.io/knative-samples/helloworld-go
          env: [{ name: TARGET, value: "World" }]
EOF
URL=$(kubectl get ksvc hello -o jsonpath='{.status.url}')     # http://hello.default.<ip>.sslip.io
NP=$(kubectl -n istio-system get svc istio-ingressgateway -o jsonpath='{.spec.ports[?(@.port==80)].nodePort}')
curl -H "Host: ${URL#http://}" http://<any-node-ip>:$NP        # -> Hello World!
```

**Sidecar injection.** To put an app's pods into the mesh, label the namespace
and add the inject annotation to the Knative Service:
```bash
kubectl label namespace myns istio-injection=enabled
```
```yaml
spec:
  template:
    metadata:
      annotations:
        sidecar.istio.io/inject: "true"
```
On Istio 1.31 the proxy is a **native sidecar** (an always-on init container), so
an injected Knative pod runs `user-container` + `queue-proxy` with `istio-init` +
`istio-proxy`, showing as `3/3` Ready.

> NodePort needs no load balancer. For real external IPs (a `LoadBalancer`
> gateway), install MetalLB and set `KNATIVE_INGRESS_TYPE=LoadBalancer`.

---

## Argo CD (GitOps)

Install [Argo CD](https://argo-cd.readthedocs.io) for GitOps-style continuous
delivery (declaratively sync apps from Git):
```bash
./deploy.sh argocd             # or set ARGOCD=true in the inventory
```
It installs Argo CD (pinned `ARGOCD_VERSION`) into the `argocd` namespace using
**server-side apply** (its CRDs exceed the client-side apply size limit), exposes
the server via `ARGOCD_INGRESS_TYPE` (NodePort by default), waits for it to be
ready, and prints the initial `admin` password.

Access it:
```bash
NP=$(kubectl -n argocd get svc argocd-server -o jsonpath='{.spec.ports[?(@.port==443)].nodePort}')
# open https://<any-node-ip>:$NP  (self-signed TLS), user: admin
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```
Change the admin password and delete `argocd-initial-admin-secret` after first
login.

---

## OpenBao (secret manager)

[OpenBao](https://openbao.org) is the open-source (Linux Foundation) fork of
Vault. This installs it as an **HA cluster with Integrated Storage (Raft, 3
replicas)** and initializes + unseals it:
```bash
./deploy.sh openbao            # or set OPENBAO=true in the inventory
```
It installs Helm if needed, deploys the pinned OpenBao chart, waits for the
pods, then **initializes** `openbao-0`, **unseals** it, and **joins + unseals**
the other replicas. The unseal keys and root token are written to
`/root/openbao-init.json` on the first master (root-only).

Use it:
```bash
kubectl -n openbao port-forward svc/openbao 8200:8200 &
export BAO_ADDR=http://127.0.0.1:8200
bao login <root-token>        # from /root/openbao-init.json
bao secrets enable -path=secret kv-v2
bao kv put secret/demo hello=world && bao kv get secret/demo
```

### Use OpenBao secrets as normal Kubernetes Secrets (External Secrets Operator)

`kubectl create secret` stores secrets in **etcd**, not OpenBao — the two are
separate. To make OpenBao the source of truth and still let apps consume plain
Kubernetes Secrets, install the **External Secrets Operator (ESO)** and wire it to
OpenBao (opt-in):
```bash
./deploy.sh external-secrets      # or set EXTERNAL_SECRETS=true in the inventory
```
This installs ESO, enables OpenBao's Kubernetes auth method with a read-only
policy/role, and creates a `ClusterSecretStore` named `openbao`. Then you keep
secrets in OpenBao and declare an `ExternalSecret`; ESO creates and keeps a normal
Secret in sync:
```bash
# 1) secret lives in OpenBao
bao kv put secret/myapp/db password=s3cr3t
# 2) ESO turns it into a k8s Secret 'db-creds' your pods can use
kubectl apply -f - <<'YAML'
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: { name: db, namespace: default }
spec:
  refreshInterval: 1h
  secretStoreRef: { name: openbao, kind: ClusterSecretStore }
  target: { name: db-creds, creationPolicy: Owner }
  data:
    - secretKey: password
      remoteRef: { key: myapp/db, property: password }
YAML
```
Verified end to end: a value put in OpenBao appears as a synced `Secret`.

## Ingress, TLS, and security scanning

### NGINX Ingress (NodePort behind HAProxy)
Installs the NGINX ingress controller as a **NodePort** service (`30080`/`30443`);
the HAProxy LB on the proxy host forwards **:80/:443** to those NodePorts, so it is
the L4 load balancer in front of your Ingresses.
```bash
./deploy.sh ingress-nginx        # on by default (INGRESS_NGINX=true)
```
During a full `./deploy.sh`, HAProxy is auto-configured with `INGRESS_LB=true`
pointing at the workers. Create an Ingress with `ingressClassName: nginx` and reach
it via the LB. Verified: `curl -H 'Host: app.example' http://<LB-IP>/` routes through
HAProxy to the ingress to your app.

### TLS with Let's Encrypt (cert-manager)
```bash
./deploy.sh cert-manager                       # installs cert-manager
ACME_EMAIL=you@example.com ./deploy.sh cert-manager   # also creates LE ClusterIssuers
```
Set `ACME_EMAIL` (in the inventory or the environment) to create the
`letsencrypt-staging` and `letsencrypt-prod` ClusterIssuers (HTTP-01 via nginx). Then
annotate an Ingress `cert-manager.io/cluster-issuer: letsencrypt-prod` and add a
`spec.tls` block. **Real issuance needs a public DNS name resolving to the LB and the
LB reachable from the internet on :80** — on a private lab the plumbing installs but
Let's Encrypt can't validate.

### Kubescape (security & compliance)
```bash
./deploy.sh kubescape            # on by default (KUBESCAPE=true)
```
Installs the Kubescape operator for continuous config/compliance and image
vulnerability scanning. Results are CRDs:
```bash
kubectl get configurationscansummaries -A           # cluster compliance
kubectl get workloadconfigurationscansummaries -A   # per-workload findings
kubectl get vulnerabilitymanifestsummaries -A        # image vulnerabilities
kubectl -n kubescape create job scan-now --from=cronjob/kubescape-scheduler  # on-demand
```

### Headlamp (open-source web dashboard)
An in-cluster, open-source web UI for the cluster, with the **Kubescape plugin** so
the security/compliance results show in a browser (no external SaaS):
```bash
./deploy.sh headlamp             # on by default (HEADLAMP=true)
```
It installs [Headlamp](https://headlamp.dev) with the Kubescape Headlamp plugin and
exposes it via the nginx Ingress at `http://headlamp.<LB_HOST>.sslip.io/` (reachable
through HAProxy, no DNS needed). Log in with a token:
```bash
kubectl create token headlamp -n headlamp --duration=24h
```
The login ServiceAccount is read-only (`view` + read on Kubescape CRDs); set
`HEADLAMP_ADMIN=true` for a cluster-admin login instead. The **Kubescape** section in
the UI shows compliance scores and image vulnerabilities; the rest is a general
Kubernetes dashboard. (Note: the open-source Kubescape operator has no built-in web
UI — Headlamp is the self-hosted way to view its data.)

> **Security:** move `openbao-init.json` out of the node into real secret storage
> and delete it; losing the keys loses access, leaking them is full compromise.
> There is **no auto-unseal** on bare metal (no cloud KMS), so after a pod/node
> restart OpenBao comes up **sealed** — re-run `./deploy.sh openbao` (or unseal
> manually with 3 keys) to unseal it.
>
> **Storage:** Raft uses BoltDB (mmap + file locks), which is **not recommended
> on NFS**. For production set `OPENBAO_STORAGE_CLASS` to local/block storage.
> The default (NFS) works for testing.

---

## Namespace isolation (Istio)

Make a namespace unable to reach other namespaces (e.g. `openbao`) while other namespaces
can still call into it. It uses the Istio sidecar installed by `./deploy.sh knative`, so it
works on **Flannel** without a NetworkPolicy-capable CNI.

```bash
./deploy.sh ns-isolation isolate my-ns                 # or on a master: sudo ./scripts/22-namespace-isolation.sh isolate my-ns
./deploy.sh ns-isolation allow my-ns shared-db         # let it reach one other namespace
./deploy.sh ns-isolation allow-external my-ns api.example.com
./deploy.sh ns-isolation status my-ns
./deploy.sh ns-isolation remove my-ns
```

A new namespace is **not** isolated automatically unless you enable `./deploy.sh auto-isolation install` (Kyverno; new namespaces only, see [docs/NAMESPACE-AUTO-ISOLATION.md](docs/NAMESPACE-AUTO-ISOLATION.md)) — otherwise run the command for each one. System
namespaces are refused, and a namespace that already has pods needs
`ISOLATION_ALLOW_EXISTING=true`. This is a **soft boundary** (enforced by the sidecar, not
the network); see the limits in the guides:

- [docs/NAMESPACE-ISOLATION.md](docs/NAMESPACE-ISOLATION.md) — isolate a new or existing namespace, verify, deploy into it, remove
- [docs/NAMESPACE-ACCESS.md](docs/NAMESPACE-ACCESS.md) — let an isolated namespace reach another namespace or an external host
- [docs/NAMESPACE-PUBLIC-INTERNET.md](docs/NAMESPACE-PUBLIC-INTERNET.md) — give new namespaces public internet on any port

---

## Backups to S3 (Velero + raw NFS sync)

Two complementary backups, both to **AWS S3**. Put the bucket + credentials in a
**private `*.local.conf`** (git-ignored) — never in a committed file.

**Velero** — Kubernetes-native backup of resources **and** persistent-volume data
(via File System Backup, so NFS-backed PVCs are copied to S3):
```bash
./deploy.sh velero      # with VELERO=true + VELERO_BUCKET/AWS_* set in your inventory
```
It installs Velero + the node agent, sets an S3 backup location, and creates a
daily schedule. Restore-tested workflow:
```bash
velero backup create test --wait
velero restore create --from-backup test
```

**Raw NFS→S3 sync** — a file-level copy of the whole export, independent of
Kubernetes:
```bash
./deploy.sh nfs-s3-sync # with NFS_S3_SYNC=true + NFS_S3_BUCKET/AWS_* set
```
Creates a CronJob that `aws s3 sync`s `/srv/nfs/k8s` to `s3://<bucket>/<prefix>/`.
It's best-effort at the file level and **skips files it can't read** (another
app's private 0600 data, e.g. OpenBao's raft files) — the job still succeeds. For
those, rely on Velero or the app's own snapshot (OpenBao: `bao operator raft
snapshot save`).

> Inventory keys: `VELERO`, `VELERO_BUCKET`, `VELERO_KEEP` (default 4),
> `VELERO_TTL` (default 30d backstop), `VELERO_EXCLUDE_NAMESPACES` (default
> `monitoring`), `NFS_S3_SYNC`, `NFS_S3_BUCKET`, `NFS_S3_PREFIX`, `NFS_S3_KEEP`
> (default 4), `NFS_S3_STORAGE_CLASS`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`,
> `AWS_SECRET_ACCESS_KEY`.

**Retention & cost (count-based + 30-day backstop):** a pruner always keeps the
**newest 4 Velero** backups (`VELERO_KEEP`) and the **newest 4 NFS daily
snapshots** (`NFS_S3_KEEP`) — so an outage can't age them away. A **30-day**
Velero TTL / S3 lifecycle is only a backstop (clears backups if they've been
abandoned that long). `monitoring` is excluded from Velero and `archived-*` from
the NFS sync to cut size. Objects use `STANDARD` (cheapest for this retention —
IA/Glacier minimum durations would cost more). Bucket has AES256 encryption +
public access blocked.

**Full restore procedures: [docs/BACKUP-RESTORE.md](docs/BACKUP-RESTORE.md)** —
Velero (full / per-namespace / selective), raw NFS→S3 file recovery, and OpenBao
raft snapshot restore. Easy restore from your machine:
```bash
./deploy.sh backups                      # list backups available in S3
./deploy.sh restore <backup-name> [ns]   # restore everything, or one namespace
```

**Total cluster loss? [docs/DISASTER-RECOVERY.md](docs/DISASTER-RECOVERY.md)** —
rebuild a fresh cluster and restore everything from S3 (Velero + restic +
OpenBao snapshot), including the off-cluster keys you must keep.

> Velero uses its **own bucket prefix** (`VELERO_PREFIX=velero`) so it can share
> the bucket with the restic NFS repo (`nfs-restic/`). Velero rejects a location
> whose root holds foreign data ("invalid top-level directory"), so never point
> Velero at the bucket root when other tools use the same bucket.

---

## Upgrading

Kubernetes only supports moving **one minor at a time** (1.36 → 1.37, not
1.35 → 1.37 in one hop — run it twice). Control plane goes first.

**Orchestrated (does the whole cluster, drains each worker):**
```bash
./deploy.sh upgrade 1.37.0
```

**Manual (per node):**
```bash
sudo bash k8s.sh upgrade 1.37.0 first-master   # on the first master
sudo bash k8s.sh upgrade 1.37.0 master         # on each other master
sudo bash k8s.sh upgrade 1.37.0 worker         # on each worker
```
Afterwards, update `K8S_MINOR`/`K8S_PATCH` in your config so new nodes match.

---

## Tear down / reset

Destroys Kubernetes on every node (does not delete the servers):
```bash
./deploy.sh reset          # asks you to type DESTROY to confirm
```
Manual per node: `sudo kubeadm reset -f`.

---

## Configuration reference

Used by both `inventory.conf` (`[settings]`) and the one-liner (env vars):

| Key | Default | Meaning |
|-----|---------|---------|
| `K8S_MINOR` | `latest` | `latest` = auto-detect newest stable; or pin a minor (e.g. `1.37`) |
| `K8S_PATCH` | *(empty)* | exact patch to pin; empty = latest on the minor |
| `CNI` | `flannel` | network plugin: `flannel` or `calico` |
| `HA_MODE` | auto/`single` | `single` or `multi` (orchestrated auto-detects) |
| `CONTROL_PLANE_ENDPOINT` | *(empty)* | VIP/LB `host:6443` — **required for HA** |
| `POD_CIDR` | `10.244.0.0/16` | pod network range (Calico prefers `192.168.0.0/16`) |
| `SERVICE_CIDR` | `10.96.0.0/12` | service network range |
| `MAX_PODS` | `110` | kubelet max pods per node (keep ≤250 with a `/24` podCIDR) |
| `INOTIFY_MAX_USER_INSTANCES` | `8192` | inotify instances/node (kernel default 128 is too low) |
| `INOTIFY_MAX_USER_WATCHES` | `1048576` | inotify watches/node |
| `METRICS_SERVER` | `true` | install metrics-server (needed for HPA + `kubectl top`) |
| `VPA` | `true` | install the Vertical Pod Autoscaler (recommender/updater/admission) |
| `VPA_VERSION` | `1.8.0` | pinned VPA release |
| `PROMETHEUS` | `true` | install kube-prometheus-stack **without Grafana** (Prometheus/Alertmanager/node-exporter/kube-state-metrics) |
| `PROMETHEUS_RETENTION` | `7d` | Prometheus local retention |
| `PROMETHEUS_STORAGE_CLASS` | *(emptyDir)* | persist the TSDB on a **local/block** SC (avoid NFS); empty = ephemeral |
| `KNATIVE` | `true` | `true` = install Knative + Istio during `./deploy.sh` |
| `KNATIVE_EVENTING` | `true` | also install Knative Eventing (brokers/triggers) |
| `ISTIO_VERSION` / `KNATIVE_VERSION` | `1.31.1` / `knative-v1.23.0` | pinned versions |
| `KNATIVE_INGRESS_TYPE` | `NodePort` | `NodePort` (no LB needed) or `LoadBalancer` |
| `KNATIVE_DOMAIN_IP` | first master | node IP for Magic DNS (`<ip>.sslip.io`) |
| `ARGOCD` | `true` | `true` = install Argo CD (GitOps) during `./deploy.sh` |
| `ARGOCD_VERSION` | `v3.5.3` | pinned Argo CD release |
| `ARGOCD_INGRESS_TYPE` | `NodePort` | `NodePort`, `LoadBalancer`, or `ClusterIP` for the Argo CD server |
| `OPENBAO` | `true` | `true` = install OpenBao (HA Raft secret manager) during `./deploy.sh` |
| `OPENBAO_REPLICAS` | `3` | Raft voters (3 or 5) |
| `OPENBAO_INGRESS_TYPE` | `ClusterIP` | `ClusterIP` or `NodePort` for the OpenBao service |
| `OPENBAO_STORAGE_CLASS` | *(default SC)* | StorageClass for Raft data (use local/block for production) |
| `VELERO` | `false` | back up cluster + PV data to S3 with Velero (needs S3 creds) |
| `NFS_S3_SYNC` | `false` | CronJob that syncs the raw NFS export to S3 |
| `VELERO_BUCKET` / `NFS_S3_BUCKET` | *(none)* | target S3 bucket(s) |
| `AWS_REGION` / `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | *(none)* | S3 region + credentials — **keep in a private `*.local.conf`, never commit** |
| `APISERVER_ADVERTISE_ADDRESS` | auto | which node IP the API server advertises |
| `STORAGE` | `longhorn` | storage backend: `longhorn`, `nfs`, or `none` |
| `LONGHORN_VERSION` | `v1.10.0` | Longhorn version (when `STORAGE=longhorn`) |
| `NFS_SERVER` | *(empty)* | NFS server IP/host — **required when `STORAGE=nfs`** |
| `NFS_PATH` | `/srv/nfs/k8s` | exported directory on the NFS server |
| `NFS_SC_NAME` | `nfs-client` | StorageClass name to create (NFS) |
| `NFS_ARCHIVE_ON_DELETE` | `true` | on PVC delete, **archive** (rename) the data instead of wiping it — protects against accidental deletion |
| `NFS_ARCHIVE_RETENTION` | `3` | keep only the last N archived copies per PVC (a CronJob prunes older); `0` = keep all |
| `NFS_ARCHIVE_PRUNE_SCHEDULE` | `0 2 * * *` | cron schedule for the archive-retention job |
| `NFS_SETUP` | `false` | `true` = `deploy.sh` sets up the NFS server on `NFS_SERVER` automatically |
| `NFS_CIDR` | auto | network allowed to mount the NFS export (e.g. `192.168.18.0/24`) |
| `NFS_SSH_USER` | `SSH_USER` | SSH user for the NFS host (if different) |
| `LB_HOST` | *(empty)* | host to auto-provision HAProxy on for HA; endpoint becomes `LB_HOST:6443` |
| `LB_SSH_USER` | `SSH_USER` | SSH user for the LB host (e.g. `debian` on a Debian proxy) |
| `BOOTSTRAP` | `auto` | `auto`=bootstrap SSH keys+sudo if any password is set; `true`/`false` to force |
| `LB_PASSWORD` / `NFS_PASSWORD` | *(empty)* | bootstrap passwords for the LB / NFS hosts (keep in a private inventory) |
| `FETCH_KUBECONFIG` | `true` | after install, copy the admin kubeconfig to `./kubeconfig` (`false` = don't) |
| `SSH_USER` / `SSH_KEY` / `SSH_PORT` | `ubuntu` / `~/.ssh/id_rsa` / `22` | SSH access (orchestrated only) |

> **Back-compat:** the old `LONGHORN=true/false` key still works — if `STORAGE`
> is not set, `LONGHORN=true` maps to `STORAGE=longhorn` and `false` to `none`.

---

## File map

| File | Purpose |
|------|---------|
| `deploy.sh` | A orchestrator — builds/upgrades/resets the whole cluster over SSH |
| `inventory.conf` | A node roles + SSH details + settings (generic example) |
| `prod1-cluster.conf` | A ready-to-run example: 3 masters + 5 workers + NFS |
| `k8s.sh` | B one-file engine (`init`/`join`/`token`/`storage`/`upgrade`) |
| `scripts/01-prereqs.sh` | modular: node prep (containerd, kube tools, sysctl, iscsi/nfs) |
| `scripts/02-init-master.sh` | modular: init first control plane + CNI |
| `scripts/03-join-node.sh` | modular: join a worker or extra master |
| `scripts/04-storage-longhorn.sh` | modular: install Longhorn |
| `scripts/04b-storage-nfs.sh` | modular: install NFS provisioner + StorageClass |
| `scripts/nfs-server-setup.sh` | set up the external NFS server (run on the file server) |
| `scripts/lb-haproxy-setup.sh` | stand up an HAProxy control-plane LB for HA |
| `scripts/09-metrics-server.sh` | install metrics-server (HPA + `kubectl top`) |
| `scripts/10-vpa.sh` | install the Vertical Pod Autoscaler |
| `scripts/11-prometheus.sh` | install Prometheus (kube-prometheus-stack, no Grafana) |
| `scripts/12-velero.sh` | install Velero and back up the cluster + PV data to AWS S3 |
| `scripts/13-nfs-s3-sync.sh` | CronJob that syncs the raw NFS export to S3 |
| `scripts/14-backup-alerts.sh` | Prometheus alerts + Velero ServiceMonitor for backup failures |
| `scripts/06-knative-istio.sh` | install Knative (Serving/Eventing) on Istio + sidecar injection |
| `scripts/07-argocd.sh` | install Argo CD (GitOps continuous delivery) |
| `scripts/08-openbao.sh` | install OpenBao (HA Raft secret manager) + init/unseal |
| `scripts/22-namespace-isolation.sh` | isolate a namespace with Istio (`isolate`/`allow`/`unallow`/`allow-external`/`status`/`remove`) |
| `docs/NAMESPACE-ISOLATION.md` | guide: isolate a new/existing namespace, verify, deploy into it |
| `scripts/23-auto-isolation.sh` | auto-isolate every NEW namespace (Kyverno policies; existing namespaces untouched) |
| `docs/NAMESPACE-AUTO-ISOLATION.md` | guide: enable, opt out, test auto-isolation |
| `docs/NAMESPACE-ACCESS.md` | guide: let an isolated namespace reach another namespace or an external host |
| `policies/psc-public-internet.yaml` | Kyverno policy: public internet on any port for new namespaces |
| `docs/NAMESPACE-PUBLIC-INTERNET.md` | guide: apply, test, allow internal IPs |
| `scripts/05-upgrade.sh` | modular: per-node upgrade |
| `scripts/list-versions.sh` | list installable Kubernetes versions |
| `scripts/lib.sh` / `config/cluster.env` | shared helpers / config for the modular scripts |

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `deploy.sh check` FAILs | verify `SSH_USER`, `SSH_KEY`, and that the user has `sudo` on the node |
| Nodes stay `NotReady` | CNI still starting — `kubectl -n kube-system get pods`; wait or check CNI logs |
| Calico pods crashloop | `POD_CIDR` must be `192.168.0.0/16` for Calico's default config |
| Worker join fails “token expired” | run `sudo bash k8s.sh token` on a master for a fresh command |
| `swap` / preflight errors | prep disables swap; re-run `k8s.sh` prep, or check `/etc/fstab` |
| Longhorn PVC stuck `Pending` | ensure `open-iscsi`/`iscsid` is running on every node (prep installs it) |
| `kubectl logs` empty / pods stuck not-Ready with "too many open files" | inotify exhaustion — prep raises `fs.inotify.max_user_instances` to 8192 (kernel default 128 is too low). On an already-running node: `sudo sysctl -w fs.inotify.max_user_instances=8192 fs.inotify.max_user_watches=524288` |
| `kubectl` from laptop | `scp master:/etc/kubernetes/admin.conf ~/.kube/config` then edit the server IP |

Useful checks:
```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl -n longhorn-system get pods
journalctl -u kubelet -f
```

---

## Security notes

- `curl | sudo bash` runs remote code as **root**. Host `k8s.sh` over **HTTPS**,
  and tell users to inspect first: `curl -sfL https://YOUR_HOST/k8s.sh | less`.
  For stronger trust, pin a release tag and publish a **SHA256** checksum.
- The orchestrator needs SSH + sudo to every node — use **key-based** auth and
  restrict who can read `inventory.conf` (it contains your topology).
- Longhorn's UI has no auth by default — keep it behind `port-forward` or add an
  ingress with authentication before exposing it.

---

## FAQ

**Does it install the newest Kubernetes?**  Yes — leave `K8S_PATCH` empty and it
takes the latest patch on the `K8S_MINOR` track. Set `K8S_MINOR` to the newest
minor for the absolute latest.

**Can I go from single-master to multi-master later?**  Yes — put a VIP/LB in
front, set `CONTROL_PLANE_ENDPOINT`, add masters to the inventory, and join
them. (Best planned up front; converting a live single-master cluster needs
care.)

**Flannel or Calico?**  Flannel is the simplest (default). Choose Calico if you
need NetworkPolicies/advanced networking — remember to use its `POD_CIDR`. On
Flannel you can still isolate namespaces with Istio (a soft boundary, enforced by the
sidecar) — see [Namespace isolation](#namespace-isolation-istio).

**Windows?**  The nodes are Linux. Run `deploy.sh` from WSL/Git Bash/macOS/Linux
(it needs `ssh`/`scp`), not native PowerShell.

**Is this production-grade?**  It uses upstream kubeadm the standard way, so the
cluster is legitimate. For real production also plan: an HA load balancer, etcd
backups, monitoring, and an ingress controller (easy to add on top).

---

## Community & contributing

This repository is maintained as part of the Nubo Native Platform.

- [Contributing guide](CONTRIBUTING.md) — how to propose and submit changes
- [Code of Conduct](CODE_OF_CONDUCT.md) — CNCF Community Code of Conduct
- [Security policy](SECURITY.md) — how to report vulnerabilities
- [Maintainers](MAINTAINERS.md)

Contact: **contribution@nubons.com**

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).
