# Bambuddy

Self-hosted Bambu Lab printer management and print-archival dashboard, deployed
as a Flux-managed `home` application using the shared
[`app-template`](../../../components/common/repos/app-template/ocirepository.yaml)
Helm chart (pinned to `4.1.1`).

This instance also runs two **print-queue virtual printers** (Bambu Lab H3C and
A1). They are not physical printers: a slicer sends a print, Bambuddy stores
it, and a person starts it later. The standalone household slicer guide is
[`SLICER-SETUP.md`](./SLICER-SETUP.md).

## Deployment profile

Single worker pinned by hostname, direct host sockets. No LoadBalancer or
Ingress for the queues and no proxy in front.

- `replicas`: 1 (single writer, SQLite; do not scale horizontally)
- `strategy`: Recreate
- `hostNetwork: true`, `dnsPolicy: ClusterFirstWithHostNet`
- Pod **pinned by hostname** to `talos10014`
  (`controllers.<name>.pod.nodeSelector["kubernetes.io/hostname"]` in
  [`app/helmrelease.yaml`](./app/helmrelease.yaml)); the queue addresses do
  **not** float.
- Virtual printers bind **directly** to their alias IPs, so no port mapping, no
  LoadBalancer/Ingress, and no `VIRTUAL_PRINTER_ADVERTISE_ADDRESS` /
  `VIRTUAL_PRINTER_PASV_ADDRESS` override (those only bridge NAT).

### Container image

`ghcr.io/maziggy/bambuddy:daily@sha256:79c9f9821c40bde046a4b33e98bd534a05b68ea8b324a1549ee500c59308e9f7`

This matches the **Dec 3 GitHub release `v1.3.3b1-daily.20261203`**
(<https://github.com/maziggy/bambuddy/releases/tag/v1.3.3b1-daily.20261203>);
runtime is `1.3.3b1`. The `-daily.20261203` suffix is a Git/date tag only; do
not use the bare `daily` tag - it moves, the digest is the identity.

Virtual printer reference:
<https://wiki.bambuddy.cool/features/virtual-printer/> and
<https://wiki.bambuddy.cool/features/print-queue/>.

## Site addressing

Worker `talos10014` is a Talos VM on routed **VLAN 100**:
- Primary IP: `10.0.100.14/22` (the Kubernetes node IP)
- IPv6 (interface, not used by the queues): `fdca:fe37:11aa:a100::14/64`

Two **interface aliases** on the same interface for the virtual printers (see
[`../../../../talos/talconfig.yaml`](../../../../talos/talconfig.yaml)):

| Alias | VP name | Printer model |
| --- | --- | --- |
| `10.0.103.20/32` | H3C Queue | Bambu Lab H3C |
| `10.0.103.21/32` | A1 Queue | Bambu Lab A1 |

Both aliases are **inside the VLAN subnet** (`10.0.100.0/22` spans
`10.0.100.0` - `10.0.103.255`) but **outside the Cilium LB-IPAM pool**
(`10.0.100.10` - `10.0.100.254`, plus `10.0.101.x` / `10.0.102.x`; see
[`../../../apps/kube-system/cilium/app/networks.yaml`](../../../apps/kube-system/cilium/app/networks.yaml)).
Cilium never assigns them to a Service or Gateway; they exist on the node only.

Because the aliases fall inside the `/22`, the kubelet node IP must never be an
alias. This is enforced by the **global** kubelet patch
[`../../../../talos/patches/global/machine-kubelet.yaml`](../../../../talos/patches/global/machine-kubelet.yaml),
which keeps `10.0.100.0/22` in `nodeIP.validSubnets` and adds a **negative
match** `!10.0.103.20/31` (a `/31` excludes both aliases in the one rule;
negative matches must come last). There is **no worker-specific patch** - the
rule is global and only excludes that pair, so control-plane and other node
addresses are unaffected. Verify the generated config **before and after**
applying the node config (see the runbook) so kubelet keeps selecting
`10.0.100.14` and never an alias.

`hostNetwork` makes the ClusterIP Service endpoint the pod IP = node IP; after
Flux reconciles it must be **`10.0.100.14:8000`**. Port-forwarding also works:

```sh
kubectl -n home port-forward svc/bambuddy 8000:8000
```

Slicers and printers reach the aliases directly over **direct routing**; do not
DNAT or reverse-proxy them. Reachability depends on the **client's subnet
routing to `10.0.103.20` / `10.0.103.21` on VLAN 100** - a VLAN-routing concern,
not something to assume just because a host is on the same LAN.

## Management access, route, and ports

- The external HTTPS `HTTPRoute` is **unchanged**: `route.app.enabled` is on by
  default, publishing `bambuddy.${SECRET_DOMAIN}` via the `kube-system` external
  gateway. For a **fresh, unauthenticated** first run, temporarily set
  `route.app.enabled: false` in
  [`app/helmrelease.yaml`](./app/helmrelease.yaml) until auth is configured,
  then re-enable. Do not change any other route setting.
- Direct TCP **8000** (web UI) is a **wildcard host-network IPv4** listener
  (`PORT=8000`), reachable at `http://10.0.100.14:8000`,
  `http://10.0.103.20:8000`, `http://10.0.103.21:8000`. If the app also listens
  on IPv6, restrict that too. Restrict inbound 8000 to trusted management
  sources before first setup, keeping the kubelet probes (`GET /health`) and
  the Gateway path reachable.
- The Bambuddy **dashboard** is reachable by permitted household users through
  the **authenticated route**; that is separate from (and not equivalent to)
  the queue **socket** exposure, which is direct TCP to the VP ports below and
  must be restricted on its own.

Each VP binds a dedicated alias IP and runs independent services (FTP, MQTT,
Bind). The ports below are on each alias IP and must be reachable only from
authorized household devices:

| Port | Proto | Purpose |
| --- | --- | --- |
| `3000`, `3002` | TCP | Bind/detect handshake (required in all modes; slicer versions differ) |
| `8883` | TCP/TLS | MQTT printer communication |
| `6000` | TCP/TLS | File transfer tunnel |
| `990` | TCP/TLS | FTPS (privileged port) |
| Per-VP slice (see below) | TCP | Passive FTPS data |
| `322` | TCP/TLS | RTSP camera - only if a virtual camera / target mirror is used |

Notes:

- **Passive range is assigned by the VP's database ID, not its name.** The first
  two VPs ever assigned IDs 1 and 2 get `50000-50009` and `50010-50019`; later
  or recreated VPs can shift. Up to `50000-50999` (100 ten-port slices) exists.
  Open only the actual ten-port range per alias from authorized clients, and
  set that rule **after** each VP is saved/enabled. Confirm the real range from
  `kubectl -n home logs deploy/bambuddy` - an `FTP passive data port range:`
  line appears next to `[H3C Queue]` / `[A1 Queue]`; re-check after a recreate.
- No **UDP 2021** / SSDP relay is needed: the queues are added manually by IP,
  so discovery is not required.
- Port 990 is privileged. The entrypoint starts as **root** and uses **gosu** to
  drop to the runtime user; the **Python binary carries the
  `cap_net_bind_service` file capability**, so the VPs can bind 990 after
  dropping privileges. No extra `securityContext` / `capAdd` is needed.
- **No Guest/WAN** sources. A router ACL is not sufficient for same-VLAN peers,
  so enforce the allow-list at the host, hypervisor, or switch boundary.

## Deployment / upgrade runbook

Single-node host-network app; the web UI and both queues live on `talos10014`.
The rollout is enforced by Flux once the config is in Git - these are checks to
perform and verify, not a claim the rollout already happened.

### 1. Back up `/app/data` first

`/app/data` holds the SQLite DB, print history, and the virtual-printer CA. Take
a consistent, **stopped** backup before changing the image, node placement, or
queue config:

1. Optionally **pause Helm reconciliation** (`flux suspend helmrelease -n home
   bambuddy`) so Flux does not fight you.
2. Scale to 0 and **wait until the pod fully terminates** before copying.
3. Copy `/app/data` - including SQLite files **and** `virtual_printer/certs/`
   (`bbl_ca.crt` **and** `bbl_ca.key`). Keep the backup **offline**, separate
   from the PVC.
4. Restore the replica count and resume (`flux resume helmrelease -n home
   bambuddy`).

### 2. Pre-flight checks

- Reserve/check both queue addresses (`10.0.103.20`, `10.0.103.21`) against
  DHCP, static leases, and ARP; they must be unused.
- VM / switch IP filtering must allow the alias IPs as frame sources.
- Direct routing to the aliases (no NAT) must work for the intended client
  subnets.
- Firewall allows the queue ports above from authorized household devices to
  both aliases. No Guest/WAN, no UDP 2021.
- Node `Ready`, `kubernetes.io/hostname` matches `talos10014`, no other
  process/pod listening on the queue ports (including low port 990).
- CephFS `bambuddy-data` PV still mounted/usable (see Storage).

### 3. Generate, validate, apply Talos config

> **Talhelper note:** generate with the repository-pinned Talhelper `3.1.17`
> (via mise); the older `3.0.29` rejects the target Talos 1.13. The updated
> strategic-merge controller patch
> [`../../../../talos/patches/controller/admission-controller-patch.yaml`](../../../../talos/patches/controller/admission-controller-patch.yaml)
> preserves the existing `admissionControl` removal and works with multi-document
> configs. Talhelper 3.1.17 may warn about Talos `v1.13.10`; apply only if
> generation exits successfully and the checks below pass.

```sh
task talos:generate-config
```

Before applying, **validate the generated machine config**: confirm the kubelet
`nodeIP.validSubnets` still includes `10.0.100.0/22` (so `10.0.100.14` remains a
valid node IP) and that the negative rule excludes both queue aliases; confirm
both alias addresses are present.

The generated network config must publish exactly one `kind: LinkConfig` document
named `eth0` (not `ethSel0`), carrying the primary `10.0.100.14/22`, both queue
aliases (`10.0.103.20/32`, `10.0.103.21/32`), and the existing default-route
gateway `10.0.100.1`; no `LinkAliasConfig` for `ethSel0` should be produced.
This targets the directly verified live interface name on this VM. Before use,
re-confirm the node interface name still matches (MAC `bc:24:11:2e:c8:04`); if the
interface was renamed or a new device appeared, do not blindly apply - update the
`interface` selector in `talconfig.yaml` first.

Only after generation and validation succeed, apply to the worker:

```sh
task talos:apply-node IP=10.0.100.14
```

After applying, verify on the live node (the resource alias for
`network.AddressStatus` is `addresses`, so `talosctl get
addresses` is valid):

```sh
talosctl --nodes 10.0.100.14 get addresses
kubectl get node talos10014 -o jsonpath='{.status.addresses}'
```

The first should list `10.0.100.14/22`, `10.0.103.20/32`, `10.0.103.21/32`; the
node `InternalIP` must remain `10.0.100.14`. Manually confirm routing to both
aliases and that the VM MAC is unchanged.

### 4. Reconcile and verify

The Flux `Kustomization` namespace is `home` (see [`./ks.yaml`](./ks.yaml)):

```sh
flux -n home reconcile kustomization bambuddy --with-source
kubectl -n home get deploy,rs,pod -o wide
kubectl -n home get svc bambuddy -o jsonpath='{.spec.clusterIP}:{.spec.ports[0].port}'
kubectl -n home get endpoints bambuddy
```

Confirm the pinned image and deployment are Ready, the pod is on `talos10014`,
and the endpoint is `10.0.100.14:8000`. Ready requires the readiness probe on
`/health` to pass - a listener on 8000 that is not the app's `/health` would
pass a TCP check but not this probe.

## Per-queue setup (Bambuddy UI)

Configure the two VPs in the authenticated UI (not in Kubernetes). All of this
lives in persisted app data; no credentials are committed and nothing is
preseeded.

Sign in as admin, go to **Settings > Virtual Printer**, click **Add Virtual
Printer**, and set the exact labels from the Dec 3 source:

| Field (UI label) | H3C Queue | A1 Queue |
| --- | --- | --- |
| `Name` | `H3C Queue` | `A1 Queue` |
| `Mode` | `Queue` | `Queue` |
| `Printer Model` | `H3C` (N10) | `A1` (N2S) |
| `Target Printer` | `Any available H3C` | `Any available A1` |
| `Bind IP` | `10.0.103.20` | `10.0.103.21` |

Select **Queue** mode (not Proxy, File Manager, or Review). Set **Auto-dispatch**
off for the manual workflow: with it off an incoming job is queued as
**unassigned** and nothing prints until a person starts it; match model, nozzle,
and AMS before starting. If you later enable auto-dispatch it follows the
model-matched scheduler, so verify end-to-end before enabling.

**Any available H3C** / **Any available A1** is the default, no-fixed-target
option. Keep it selected so jobs are model-matched, not tied to one device.

Set **distinct access codes** (exactly 8 chars) or authorized personal slicer
codes. **Share the public CA** via a trusted page/source (Connect slicer page or
admin file), share each code **privately**, never share the CA **private key**.

Set all of the above **before** enabling the VP, then toggle **Enabled last** -
a VP with no bind IP will not start. The card's **stethoscope button** runs the
built-in diagnostic (services running, bind IP live, ports 990/8883/3002
listening, TLS chain present).

Point users at [`SLICER-SETUP.md`](./SLICER-SETUP.md) for slicer-side steps (CA
install, add by IP, match model, use Send not Print).

## Smoke test

Test from an actual routed household device, not the node:

- `nc -zv 10.0.103.20 3000` / `3002` (repeat for `10.0.103.21`) only proves a
  TCP listener exists; a real **pair + upload** confirms the TLS handshake and
  file transfer end-to-end.
- Upload a small print to each queue and confirm it lands in the Print Queue as
  **unassigned** - a successful upload is not a print.
- Check logs, `/health`, and the VP diagnostic. Triage credential, ACL, TLS, or
  passive-port issues (the actual ten-port range).
- Verify **denied sources** are rejected.
- These tests must not start a print: with auto-dispatch off, confirm nothing is
  printing.

## Single-node outage and rollback

Both queues and the aliases are pinned to `talos10014`; if the node is down the
web UI and queues are unavailable (the ClusterIP Service has no other endpoint).
This is expected for a single-replica host-network app.

For rollback, do **not** assume an image-only downgrade is safe. The data lives
on CephFS and the SQLite schema/CA may differ between versions. Restore from
the **offline backup** (including the CA key) and then roll the image back.

## Storage

### `/app/data` (persistent)

All application state (including the SQLite database and print job history)
lives in `/app/data`, backed by the `bambuddy-data` PVC. This is the only data
you need to back up.

- The PVC/PV pair is defined in [`app/pv-ceph.yaml`](./app/pv-ceph.yaml)
  following the `actual` app's CephFS static-PV pattern.
- Capacity is **10Gi** (the requested/declared capacity of the PVC/PV). This is
  not an enforced CephFS quota: the filesystem can grow past 10Gi. Monitor
  usage; Bambuddy stores per-printer history and can grow with many jobs, and
  if you need hard server-side limits, configure a quota on the CephFS export.
- The CephFS `rootPath` is `/volumes/csi/k8s-home/bambuddy/data`. **Create this
  directory on the CephFS share in advance** and ensure its ownership matches
  the `PUID`/`PGID` used by the container, which are resolved from cluster
  substitutions (not necessarily from `cluster-secrets` specifically), and that
  it is writable by that UID/GID. If the directory is missing or not writable,
  the container cannot initialize its database.

#### SQLite on CephFS

This storage pattern is inherited from the `actual` app, which also uses an
embedded SQLite database. CephFS is a network filesystem, and it is not
automatically safe for SQLite: the locking and `mmap`/shared-memory behavior
depend on how the database is opened and on what the filesystem supports.
Running a **single replica** with a **Recreate** strategy reduces concurrent
access, but it does **not** by itself establish that CephFS and this SQLite
build are compatible.

Before relying on this deployment, verify that the upstream-supported locking
and `mmap`/shared-memory behavior are compatible with this SQLite build on a
network filesystem, or move `/app/data` to a local/block-backed volume. Do not
scale the deployment horizontally while data lives on CephFS. If you observe
SQLite lock errors, prefer a local/block-backed volume (hostPath/local-path) or
a real database for `/app/data`. Note that choosing `ReadWriteOnce`/local
storage removes the network-filesystem concern but does not by itself make
multiple SQLite replicas safe: a database with a single writer still has the
same concurrency constraint.

### `/app/logs` (ephemeral)

`/app/logs` is an `emptyDir`, so it survives container restarts but is wiped
when the pod is replaced/recreated. Logs are intentionally excluded from
backups.

## Expected state

On success: the deploy is `Ready`, the pod is on `talos10014`, the Service
endpoint is `10.0.100.14:8000`, and the image is the pinned digest (runtime
`1.3.3b1`), with the entrypoint left as image default and no custom `runAs`.
`replicas` / `strategy` / `hostNetwork` / hostname pinning are as in the
Deployment profile; the node IP, queue aliases, and kubelet exclusion are as in
Site addressing. No global ADVERTISE/PASV override, no LB/Ingress for the
queues, and authentication must be enabled in the UI before the route exposes
it.
