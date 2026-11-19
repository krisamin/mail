# mail

> 2026-11-19: ara.ax 메일 서버는 github.com/ara-ax/maild 로 역사째 떼어 갔다. 이 저장소는 마로 개인
> krisam.in 용이다. /internal/v1 과 사건 웹훅 코드는 남아 있지만 운영(ns mail)에서는 env 를 비워 꺼 두었고,
> MAIL_FORWARD_DOMAIN(ara.ax 를 ara1 maild 로 넘김)만 공인 IP 하나 때문에 쓴다.

A self-hosted, multi-tenant mail server built around OAuth — from scratch, in Go.

Think mailcow, but OIDC-first: humans sign in with your identity provider
(Authentik, Keycloak, ...), accounts are provisioned on first login, and mail
clients authenticate with revocable app passwords. Protocol framing
(SMTP/IMAP) is delegated to battle-tested libraries; storage, queueing,
routing, multi-tenancy, and the management plane are implemented here.

## Features

- **Multi-domain, multi-tenant** — serve any number of domains and accounts
  from one deployment. Cross-domain mail between hosted domains is delivered
  internally, never leaving the server.
- **OIDC-first identity** — an account *is* an OIDC subject. First login
  provisions the account, its primary address, and an INBOX (JIT). No
  passwords stored for humans, ever.
- **App passwords** — mail clients (Thunderbird, Apple Mail, ...) authenticate
  IMAP/SMTP with per-device app passwords: generated once, shown once,
  revocable, argon2id-hashed.
- **Service accounts** — system accounts with no login (bots, notification
  senders). Address + app passwords only; a synthetic OIDC subject makes web
  login structurally impossible.
- **Addresses as first-class objects** — one account owns many addresses
  across domains, including `*@domain` catch-alls. Resolution priority:
  exact match > wildcard. Send-as is enforced for every owned address.
- **Outbound queue + relays** — per-recipient queue with exponential backoff,
  DB-managed SMTP relays (per-domain assignment, write-only credentials),
  no restart needed to change relays.
- **DKIM / SPF / DMARC** — per-domain DKIM signing (RSA-2048 / Ed25519, keys
  generated in the admin UI with the DNS TXT value handed to you), inbound
  SPF/DKIM/DMARC verification recorded as `Authentication-Results`, and
  optional DMARC policy enforcement (`p=reject` → 550, `p=quarantine` → Junk).
- **Hardened by default** — IP-based brute-force protection on IMAP/SMTP
  auth, HTTP timeouts, graceful shutdown (SIGTERM-safe for rolling updates),
  optional TLS on protocol ports, timing-safe argon2id app passwords.
- **DNS self-check** — one click queries public DNS (1.1.1.1) for
  MX/SPF/DKIM/DMARC and diffs against expected values.
- **Webmail that reads like a mail client** — folder rail, message list and
  reading pane side by side; HTML mail rendered inside a sandboxed frame with
  remote images blocked until asked for; search, multi-select batch actions,
  keyboard navigation (j/k/enter/e/#), autosaving drafts.
- **One shell for everything** — mail, personal settings and server admin are
  three areas of a single app (one rail, one account menu), not three
  separately built pages.
- **Permission groups** — a default group is the floor everyone stands on;
  groups stacked above it win where they have an opinion (Discord's role
  model). Out of the box: mail inside the server and mail from outside are
  fine, sending to the outside world needs a group that grants it. Domains
  keep their own kill switch, and mail between addresses hosted here is never
  blocked. App passwords can be scoped to reading (IMAP) or sending (SMTP).
- **Per-account appearance** — theme (system/dark/light) and display language
  live on the account, so they follow the person to any browser.
- **Internal API for one trusted backend**: opt-in `/internal/v1` behind a
  service token: provisioning, UID-cursor sync, flags, raw send (iMIP-safe),
  plus HMAC-signed mail event webhooks. See
  [docs/internal-api.md](docs/internal-api.md).
- **Embedded migrations** — the daemon converges any database (empty or
  existing) to the current schema on boot. Single binary, k8s-friendly.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│ maild (Go, single binary)                                │
│                                                          │
│  :1143 IMAP    ← emersion/go-imap v2 backend             │
│  :2525 SMTP    ← emersion/go-smtp (MX, recipient-checked)│
│  :2587 SMTP    ← submission (STARTTLS, SASL PLAIN)       │
│  :2465 SMTPS   ← submission (implicit TLS, RFC 8314)     │
│  :8080 REST    ← admin + self-service API (OIDC JWKS)    │
│                                                          │
│  outbound queue worker (backoff, DKIM signing, relays)   │
└──────────────┬───────────────────────────────────────────┘
               │
        PostgreSQL (metadata + message blobs)

web/ — React Router v8 (Bun) UI: OIDC code flow, session cookie,
       calls the REST API server-side with the user's id_token
```

Two layers:

- **Protocol engine** — `emersion/go-smtp`, `go-imap`, `go-message`,
  `go-msgauth` handle RFC compliance; this repo implements their backends.
- **Management plane** — PostgreSQL storage, outbound queue, address
  resolution, multi-tenancy, OIDC auth, REST API, and the web UI are
  designed and implemented from scratch.

## Identity model

```
account  = one OIDC subject (or a service account)
└── address[]  — mail addresses owned by the account, across any domain
    ├── maro@example.com     (primary, auto-registered on first login)
    ├── hello@example.com    (added by an admin)
    └── *@other-domain.com   (catch-all)
```

| Who | How they authenticate |
|---|---|
| Humans (web UI) | OIDC authorization code flow |
| Mail clients (IMAP/SMTP) | App passwords issued via the web UI |
| Bots / services | Service account + app password (no web login) |

Login gate: the OIDC email's domain must be registered on the server —
first login then JIT-provisions the account (idempotent; re-login after IdP
user re-creation re-attaches by email). Address management is admin-only.

## Tech stack

| Layer | Choice |
|---|---|
| SMTP/IMAP framing | `emersion/go-smtp`, `emersion/go-imap` v2 |
| Message parsing | `emersion/go-message` |
| DKIM/DMARC/SPF | `emersion/go-msgauth`, `blitiri.com.ar/go/spf` |
| Metadata + blobs | PostgreSQL (`jackc/pgx`) |
| Admin/self-service API | Go `net/http` (1.22+ pattern routing), OIDC via `coreos/go-oidc` |
| Web UI | Bun + React Router v8 + Vite 8 + Tailwind CSS v4 |
| Deployment | Docker images (distroless-style), Kubernetes-friendly |

## Development

Requirements: Go 1.26+, Bun 1.3+, Docker.

```bash
cp .env.example .env
make up          # dev infra: Postgres (+ Keycloak dev IdP)
make run         # maild on host — IMAP :1143, SMTP :2525/:2587, API :8080

cd web && bun install && bun run dev   # UI on :5573

make db-test     # integration tests (needs the compose Postgres)
make check       # build + vet before committing
make help        # everything else
```

The integration test suite covers the full protocol round trip: SMTP
delivery → IMAP read-back, submission auth, queue retries, DKIM
sign/verify, JIT provisioning, admin API authorization, and the address
model (priority, catch-all, send-as, last-address protection).

Tests share the dev database and truncate it — run with `-p 1` and re-seed
afterwards (`make seed-dev`).

## Configuration

Everything is environment variables — see [.env.example](.env.example).
The essentials:

| Variable | Purpose |
|---|---|
| `MAIL_DSN` | PostgreSQL connection string |
| `MAIL_HOSTNAME` | Server name for EHLO/Received headers |
| `MAIL_TLS_CERT` / `MAIL_TLS_KEY` | TLS for protocol ports (IMAP implicit TLS, SMTP STARTTLS). Empty = plaintext behind a proxy |
| `MAIL_DMARC_ENFORCE` | `true` = honor sender DMARC policy (reject → 550, quarantine → Junk) |
| `MAIL_OIDC_ISSUER` | OIDC issuer URL (empty = dev mode, no auth) |
| `MAIL_OIDC_CLIENT_ID` | Audience for token verification |
| `MAIL_ADMIN_GROUP` | OIDC group granting admin access (default `mail-admin`) |
| `MAIL_INTERNAL_TOKEN` | Service token for `/internal/v1` (empty = routes absent), see [docs/internal-api.md](docs/internal-api.md) |
| `MAIL_EVENT_URL` / `MAIL_EVENT_SECRET` | Mail event webhook target and HMAC key (both set = on) |
| `MAIL_BAO_ADDR` / `MAIL_BAO_ROLE` | OpenBao address and Kubernetes-auth role. Set = relay passwords live in OpenBao and the `relay.password` column is kept blank (see DD-17). Empty = passwords stay in the column (dev/tests). `ADDR` without `ROLE` refuses to start |
| `MAIL_BAO_MOUNT` / `MAIL_BAO_PREFIX` | KV v2 mount (default `secret`) and path under it (default `mail/relay`; a relay's password is `<prefix>/<relay id>`, field `password`) |
| `MAIL_BAO_AUTH_MOUNT` / `MAIL_BAO_JWT_PATH` | Kubernetes auth mount (default `kubernetes`) and service account token file (default the pod's) |

Domains and outbound relays are managed entirely in the DB through the
admin UI — no bootstrap or relay env vars (the relay *password* may live in
OpenBao, `MAIL_BAO_*` above). Anyone can log in via OIDC;
accounts receive a mailbox only when their email domain is registered
(retroactively backfilled when the domain is added later).

## Project layout

```
cmd/maild/          # the daemon: wires every server together
internal/
  api/              # REST API (admin + self-service + internal), OIDC verification
  auth/             # DKIM sign/verify, SPF, DMARC
  imap/             # go-imap v2 session backend
  queue/            # outbound queue worker, relay resolution, DKIM signing
  smtp/             # MX receive + submission backends
  webhook/          # signed mail event webhook (best-effort pokes)
  store/            # domain types + Store/AdminStore interfaces
    migration/      # embedded SQL migrations (run on boot)
    postgres/       # pgx implementation
web/                # React Router v8 UI (Bun)
  app/components/   # atomic UI kit shared across routes
docs/               # design decision records
spikes/             # throwaway learning experiments
```

## Status

Actively developed and running in production for the author's domains.
Current focus (Phase 4): deliverability hardening, anti-spam, TLS on
protocol ports, backups. See commit history for the detailed changelog.

## License

MIT
