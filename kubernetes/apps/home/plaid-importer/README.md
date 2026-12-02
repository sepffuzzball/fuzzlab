# Plaid Importer (Actual Budget)

Operator steps for the verified custom Plaid importer for Actual Budget. This
manifest set is ready (manifests + generated credentials), and real production
Plaid credentials are now populated in the SOPS-encrypted Secret. Nothing in
this README is encrypted; secrets live only in the SOPS files. The app is not
yet deployed live (see Ready vs deployed).

## Ceph path prerequisite

The app persists to a static Ceph volume. The Ceph root path must exist on the
cluster before the app can mount it:

```
/volumes/csi/k8s-home/plaid-importer/data
```

If it does not already exist, create it via the same CephFS pool/volume used by
the other home apps (see `pv-ceph.yaml`; `clusterID` and `fsName` are copied
from the `actual` app). The directory holds the SQLite DB, Plaid tokens, the
Actual encrypted credential cache, and the Plaid/Actual working data.

## Plaid credentials (populated, required)

`secrets.sops.yaml` already contains `PLAID_CLIENT_ID` and `PLAID_SECRET`. The
container references those two env vars through `valueFrom.secretKeyRef`. The
app-template values schema rejects an explicit `optional` field on
`secretKeyRef`, so the field is omitted and Kubernetes defaults `optional` to
`false`, making both keys REQUIRED. If either key is ever absent, the app
deliberately fails closed rather than start.

To rotate or replace the credentials later (future maintenance, not required to
get started), decrypt and edit:

```
sops kubernetes/apps/home/plaid-importer/app/secrets.sops.yaml
```

and update under `stringData` (then save; SOPS re-encrypts):

```yaml
stringData:
  APP_USER: admin
  # ... existing generated entries ...
  PLAID_CLIENT_ID: <production Plaid client id>
  PLAID_SECRET: <production Plaid secret>
```

Never paste real secret values into the chat or commit them unencrypted; SOPS
encryption keeps the Secret safe at rest.

The fail-closed behavior only applies if the keys are missing: without
`PLAID_CLIENT_ID` / `PLAID_SECRET` the kubelet cannot resolve the env var source
and fails to create the container with a CreateContainerConfigError, which is
the intended fail-closed behavior. Because the keys are required, an install
missing them would block on readiness, time out, and roll back.

## Generated bootstrap credentials (keep stable)

These values were generated during setup (not during a Flux render; rendering
does not regenerate them) and are already stored SOPS-encrypted:

- `APP_USER` - login username (default `admin`)
- `APP_PASSWORD` - operator-managed seeded login password
- `SESSION_SECRET` - session signing secret (64 hex chars)
- `TOKEN_ENCRYPTION_KEY` - 32 bytes base64, encrypts stored Plaid/Actual
  credentials at rest

These are generated once. Do NOT regenerate them, or the app logs everyone out
and can no longer decrypt previously stored credentials. Retrieve them locally
when needed:

```
sops --decrypt kubernetes/apps/home/plaid-importer/app/secrets.sops.yaml
```

`APP_USER` / `APP_PASSWORD` seed authentication only when the user database is
empty. Changing `APP_PASSWORD` in the Secret does NOT reset the password of an
already-created user (the app has no advertised reset flow); change it only
when re-seeding an empty database.

## Plaid dashboard configuration

Register the exact HTTPS callback URL in the Plaid dashboard so the link flow
can return to the app:

```
https://plaid.fzbl.xyz/link/oauth-return
```

Production Plaid is required (`PLAID_ENV=production`) and the app requests the
`transactions` product with US-only accounts and `en` language. Real
institution/account support through the Plaid `transactions` product is NOT
guaranteed for every bank.

## Actual Budget API key

The app talks to Actual over the API using a budget-scoped API key, not a
password. To create one:

1. In Actual, go to Settings > General > Security > API keys and create a key
   scoped to the target budget.
2. Open a profile in the importer at https://plaid.fzbl.xyz and select the
   API-key authentication method. The profile's Actual server URL is
   https://budget.fzbl.xyz.
3. Enter the budget's Sync ID and the API key.

The E2EE (budget encryption) password is a separate credential from the API key.
The importer does not set `ACTUAL_SERVER_PASSWORD` or `ACTUAL_SERVER_API_KEY`
env vars; those are profile-level values entered in the UI.

## Account mapping

Map only the Comenity BHPhoto / PayPal Credit accounts after verifying they
support Plaid Transactions. Avoid overlap with accounts already synced through
SimpleFIN; leave those other accounts untouched. After the first manual sync,
check for duplicates before enabling in-app sync schedules.

## Operator validation notes

- The 5Gi static PV capacity is a declaration, not an automatic CephFS quota.
  Verify the volume is actually writable before relying on it.
- SQLite WAL/recovery: after any pod reschedule or crash, confirm the database
  recovers cleanly on the disposable data directory before running real imports.
- Secure session login over https: verify the login page is served over https
  (not merely that `/healthz` returns 200), especially since TLS terminates at
  the external gateway.

## Ready vs deployed

These changes are only prepared in this worktree; no commit, push, or live
apply has happened. The configuration is prepared for Flux to reconcile once
this branch is merged and committed to main, but do not claim the app is live
until you verify it. Because the HelmRelease sets `spec.install.disableWait:
true`, a Helm release that reports Ready alone does not prove the workload is
healthy - that flag bypasses Helm's initial readiness wait at install time, not
Kubernetes readiness or authentication checks. Confirm the actual pod became
Ready, the startup/readiness probes pass, and the login page is served over
https before calling the deployment live. The manifests and generated
credentials are otherwise ready.
