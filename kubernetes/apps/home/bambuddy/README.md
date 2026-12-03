# Bambuddy

[Bambuddy](https://github.com/maziggy/bambuddy) is a self-hosted Bambu Lab
printer management and print-archival dashboard for monitoring your printers
and keeping a record of print jobs. It is deployed as a Flux-managed `home`
application using the shared
[`app-template`](../../../components/common/repos/app-template/ocirepository.yaml)
Helm chart (pinned to `4.1.1`).

## Host networking and LAN exposure

The pod runs with `hostNetwork: true` (and `dnsPolicy: ClusterFirstWithHostNet`
so in-cluster service discovery still works). This binds the application
directly to the node's network interfaces: port **8000** is a host-network
listener, not a Kubernetes `NodePort`, so Bambuddy is reachable from the LAN
only through the IP of the node the pod is currently scheduled to. This is
intentional: the first setup should be reachable from a workstation on the same
network before external routing is enabled.

> Note: port 8000 is not guaranteed free on the host just because no other
> `home` app uses `hostNetwork`. A process on the node or a pod in another
> namespace can bind the port and collide. If Bambuddy fails to start, check
> which node the pod is scheduled to and verify nothing else is listening on
> 8000 there.

Because a ClusterIP Service is still generated for inward routing, you can use
port-forwarding as a convenience:

```sh
kubectl -n home port-forward svc/bambuddy 8000:8000
```

Then open <http://localhost:8000>.

## First-run setup (safe setup)

Because the app binds directly to the host network on port **8000**, the
external `HTTPRoute` is **not** an access-control boundary: the app is still
reachable from outside the cluster, and the `cluster-ip` for the Service is only
inward-facing. Before first deployment/setup, restrict inbound TCP **8000** on
**every** eligible Kubernetes node to trusted management sources (e.g. via a
firewall or node security group), so the unauthenticated first-run instance is
not exposed to the wider LAN. Then:

1. Reach the UI via the port-forward above (or directly via
   `http://<node-ip>:8000`).
2. In the Bambuddy UI, set up an admin account / enable authentication.
3. Add your printers manually and enter their credentials (IP, serial, access
   code, etc.). These are stored in Bambuddy's own database, not in Kubernetes
   Secrets.
4. Verify authentication is active and that the app rejects unauthenticated
   access (loading it through the route/browser should require a login, not leak
   data).

### Route status and safe first run

The external `HTTPRoute` (`route.app.enabled`) is **enabled** by default, so
Flux publishes `bambuddy.${SECRET_DOMAIN}` over HTTPS through the external
`kube-system` gateway (exactly like the `actual` app). Authentication must be
configured before the app is exposed this way. If you deploy before completing
the setup above, safely disable the route until authentication is configured:
temporarily set `route.app.enabled` to `false` in
[`app/helmrelease.yaml`](./app/helmrelease.yaml), then set it back to `true`
once authentication is active.

No Kubernetes Secret is required for this release: all credentials are provided
through the Bambuddy UI.

## Storage

### `/app/data` (persistent)

All application state (including the SQLite database and print job history)
lives in `/app/data`, backed by the `bambuddy-data` PVC. This is the only data
you need to back up.

- The PVC/PV pair is defined in
  [`app/pv-ceph.yaml`](./app/pv-ceph.yaml) following the `actual` app's CephFS
  static-PV pattern.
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

- `replicas`: 1 (single writer, SQLite; do not scale horizontally)
- `strategy`: Recreate
- Container image pinned to `ghcr.io/maziggy/bambuddy:1.3.2`
  (`pullPolicy: IfNotPresent`); the entrypoint is left as the image default
  (it chowns then drops privileges, so no custom `runAs` override is needed).
