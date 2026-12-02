# Changelog

## 2026-12-02 — sync server v1.0-beta.52

- `identity`, `notesnook-server` and `sse` run `streetwriters/*:v1.0-beta.52` (were v1.0-beta.46). `monograph` stays on `1.3.1`, still upstream's newest. Upstream's compose file and `.env` are unchanged in this range, so no service or variable was added.
- **Attachments (beta.52):** downloads are always served as `application/octet-stream` with `Content-Disposition: attachment`, uploads are stored as `application/octet-stream`, and new uploads must be named by the client's hash (letters and digits, 1 to 64 characters). Existing attachments keep the older naming rule and stay reachable. Adding an attachment that was deleted before no longer fails (beta.48).
- **Identity (beta.49, beta.51):** on the opt-in OpenIddict engine (`IDENTITY_ENGINE=openiddict`), the keys that sign password-reset and email-confirmation links now live in MongoDB (a `dataprotection.keys` collection, encrypted with `NOTESNOOK_API_SECRET`), so those links survive a redeploy. This template runs the default engine, which still keeps those keys inside the `identity` container, so a link sent before a redeploy of `identity` stops working, as before; the upgrade check found no `dataprotection.keys` collection. Email addresses are checked more strictly at signup, suspended accounts cannot reset a password, MFA setup and account recovery are rate-limited per user and client, and forwarded client addresses are trusted only from private or loopback peers. An optional external email check (`EMAIL_VALIDATOR_URL`, `EMAIL_VALIDATOR_SECRET`) is off unless set.
- **Sync and events:** `/health` no longer includes Redis (the full check moved to `/ready`), a Redis outage no longer fails sync, and the events server logs a failed message instead of crashing. This template runs without Redis, as upstream's compose file does, so the `/health` healthchecks are unaffected.
- Inbox API requests are rate-limited to 60 a minute per client and new inbox API keys need a future expiry or `-1`.

### Upgrading an existing deployment

Nothing to change: no variable was added or renamed, and `INSTANCE_NAME` and `DISABLE_SIGNUPS` keep their values.

1. Back up the `mongo` volume, as before any upgrade of a beta release.
2. Redeploy `identity`, `notesnook-server` and `sse` together from this repository's `main`. They talk to each other over the internal WAMP port, so keep them on the same version.
3. Password-reset or email-confirmation links sent shortly before the upgrade stop working afterwards (they expire after two hours anyway); ask for a new one.

Rehearsed on Railway on 2026-12-02: a one-click deploy of the beta.46 template with an account and an uploaded attachment, then the three services moved to this release on the same volumes. All three healthchecks passed; the account signed in with its password (a wrong one was refused), the old attachment downloaded byte-identical (now as `application/octet-stream` with `Content-Disposition: attachment`), a new upload worked, and an upload named `page.html` was refused with 400. `INSTANCE_NAME` and `DISABLE_SIGNUPS` kept their template defaults.

## 2026-11-02 — sync server v1.0-beta.46

- `identity`, `notesnook-server` and `sse` run `streetwriters/*:v1.0-beta.46` (were v1.0-beta.36).
- **Security fixes:** WAMP, the services' internal RPC (password reset, user deletion, subscription changes, SSE), was reachable without authentication at `/wamp` on every public port. It now listens only on a separate internal port (each service's port + 1, so 8081 here) and requires a token derived from `NOTESNOOK_API_SECRET`. Also: refresh tokens rotate on every use, sign-in with an MFA code requires the password, password reset accepts only tokens from the reset flow, the CORS proxy refuses internal addresses, S3 object names are validated whole. Identity also gains an opt-in OpenIddict token engine (`IDENTITY_ENGINE=openiddict`) whose keys are encrypted with `NOTESNOOK_API_SECRET`; the default stays IdentityServer4.
- **`minio` now runs `pgsty/silo:RELEASE.2026-09-16T00-00-00Z` with `pgsty/mc`.** MinIO's own images were removed from Docker Hub, so every new deploy failed to build this service ("pull access denied" for `minio/mc`). Silo is the MinIO fork upstream's compose file switched to; it keeps the same S3 API, health endpoints, `MINIO_ROOT_*` variables and on-disk layout (`.minio.sys`). The service keeps its name, so the other services' references are unchanged.
- Nothing to wire: the three services already share `NOTESNOOK_API_SECRET` and reach each other by private hostname, and Railway's private network carries the new port. Writes now always run in a transaction, which the template's single-node replica set supports.

### Upgrading an existing deployment

Nothing to change. **Back up `mongo` first**: from this release every write runs in a transaction. Redeploy `identity`, `notesnook-server` and `sse` together, since an old service cannot reach a new one's WAMP port. Back up the `minio` volume too before its first start on Silo.

## 2026-09-09 — initial release

Six services for the self-hosted Notesnook sync server, pinned:

- `identity`, `notesnook-server`, `sse` from `streetwriters/*:v1.0-beta.36`; `monograph` from
  `streetwriters/monograph:1.3.1`. Each is a thin wrapper that bakes the fixed self-hosted
  settings (self-hosted mode, the Railway port, database names, the S3 bucket and region) so
  they are not deployment inputs.
- `mongo` from `mongo:7.0.12`, wrapped to initiate a single-node replica set at startup. The
  set is advertised on `localhost` and clients connect with `directConnection=true`, because a
  single-node set on private networking cannot recognise its own overlay hostname as a member.
- `minio` from `minio/minio:RELEASE.2024-07-29T22-14-52Z` with `mc`, wrapped to create the
  `attachments` bucket and keep data in a subdirectory of the volume so a root-owned
  `lost+found` is not mistaken for a bucket.

Wiring: every inter-service URL and the shared `NOTESNOOK_API_SECRET` and MinIO credentials
are Railway references; the secret and credentials are generated with `secret()`. Each service
builds from its own directory in the repository. Volumes on `mongo` and `minio`; HTTP
healthchecks on the five public services.

### Upgrading

Bump the image tag in the relevant `<service>/Dockerfile` and redeploy that service. Volumes,
including notes, attachments and the database, are kept. Read upstream's release notes before
crossing a schema change.
