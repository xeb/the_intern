# The Surrounding Estate

*Optional companion services that grow around the house without turning it into a monolith.*

`~/p/master` can live happily on its own with a single messaging bridge. As a household leans on
the Intern, though, distinct jobs emerge — home devices, secrets, OAuth refreshes, screenshots,
browser automation, remote machines, local inference. Keeping each one in a **small, focused,
single-purpose service** keeps `~/p/master` clean, readable, and easy to reason about.

Every service below is described by **architectural role** (pure shape). Where an intentionally
public, scrubbed reference implementation already exists, it is linked inline — build your own in
any language you like, keep real hostnames, domains, ports, and inventories out of public repos
(see [CONTRACT.md](CONTRACT.md)), and adopt only the pieces your house actually needs.

---

## Service conventions

A handful of uniform habits let dozens of small services run on one always-on host without chaos:

- **One library, two faces.** When a capability serves both humans and agents, put the integration
  in one core library and compile two entrypoints (or one multi-mode binary): a **CLI** for
  terminals/agents (`status`, `doctor`, `--json`, `--dry-run`, zero interactive confirmation
  prompts) and a **web daemon** for browsers. Never implement the same device API twice.
- **User-level `systemd` units.** Run services under `systemctl --user` (no `sudo`, survives
  logout via lingering). Set **`Restart=always`** rather than `on-failure` — `systemd` treats
  `SIGHUP` as a clean exit, which can otherwise leave a tunnel or daemon dead.
- **Atomic binary updates.** Copying a new compiled binary over a running one fails with
  `ETXTBSY` ("Text file busy"). Copy beside it and rename (`cp app app.new && mv -f app.new app`),
  then restart the unit.
- **Loopback by default.** Bind daemons to `127.0.0.1:<port>`, never `0.0.0.0`, unless an explicit
  LAN exception is documented and intentional. For local CLI-to-daemon calls that should not touch
  TCP or require `sudo`, expose a **mode-`0600` Unix domain socket** alongside the fail-closed TCP
  listener.
- **One multiplexed edge tunnel.** Run a single user-level tunnel daemon fronting all remote-access
  services, paired with an edge identity provider (e.g., Google OAuth) and static hosting for plain
  sites. Always end ingress rules with a catch-all `404`.
- **`FOR_CLIENTS.md` in every sibling repo.** Pair each service's `README.md` and `AGENTS.md` with
  a compact `FOR_CLIENTS.md` wire contract (endpoints, CLI flags, exit codes, status shapes, trust
  warnings) so the Intern can consume it without reading implementation code (see
  [alexa-cli/FOR_CLIENTS.md](https://github.com/xeb/alexa-cli/blob/main/FOR_CLIENTS.md) for a
  public example).
- **Single-owner upstream loops.** If an external vendor API permits only one active client per
  account (common for cameras/alarms), assign **one** daemon to hold the connection and write
  snapshots to disk for every other reader. Serialize cloud-history fetches with `flock` (see
  [ring-bridge](https://github.com/xeb/ring-bridge) for a concrete Rust implementation).

---

## Companion services by role

### 1. Control plane & household systems

| Role | What it does | Key design detail | Public implementation |
| --- | --- | --- | --- |
| **Unified home CLI & daemon** | Wraps alarm, cameras, sensors, climate, garage, vehicles, speakers, router/network modes, pool/spa, calendar, location, and a service health checklist behind one CLI and status page. | One shared library; `doctor` prints each broken credential/device with its exact fix command; composes standalone device bridges/CLIs below. | — *(compose from device CLIs below)* |
| **Ring Alarm & camera bridge** | Single-client daemon for Ring Alarm and cameras: live Alarm WebSocket, camera snapshots, v11 cloud video history + post-preroll frame extraction, and local arm/disarm. | Advisory `flock` lease enforces Ring's one-client rule; preserves wrapped `base64(JSON{...})` rotating OAuth refresh tokens (`pnc`, `hid`, `rt`); atomic `snap-*.jpg` & fail-closed `ring-status.json`; mode-`0600` `SO_PEERCRED` Unix control socket. | **[ring-bridge](https://github.com/xeb/ring-bridge)** *(Rust)* |
| **Smart garage door CLI** | Checks door state and opens/closes Chamberlain & LiftMaster myQ garage door openers. | Zero-dependency Python 3; OAuth 2.0 + PKCE + Email MFA with rolling `0600` refresh tokens; pluggable password/OTP hooks (`systemd-creds`, `pass`, `op`, Keychain, custom mail script); live state-transition polling (`--json`). | **[myq](https://github.com/xeb/myq)** *(Python 3)* |
| **Vehicle telemetry & climate CLI** | Reads vehicle status (battery, charging, climate, locks, TPMS, software) and controls wake, climate/preheating, locks, and charging. | Written & formally verified in [Rattle](https://github.com/anthropics/rattle) (`#[total]` compile-time proofs on charge limits, temperature clamping, and TPMS math); memory-scrubbing C FFI HTTP/2+TLS 1.3 shim; default TPM2-sealed `systemd-creds` storage. | **[tesla-cli](https://github.com/xeb/tesla-cli)** *(Rattle + C)* |
| **Smart-speaker & Echo CLI** | Sends whole-house announcements or room-targeted TTS, lists Echo devices, pulls voice transcript history, and round-trips text prompts through Alexa Voice Service. | Rust CLI + library; AVS HTTP/2 with local Piper TTS and local `whisper-rs` transcription; built-in token-check/login-relay hooks for a token guardian; ships `FOR_CLIENTS.md`. | **[alexa-cli](https://github.com/xeb/alexa-cli)** *(Rust)* |
| **Web messaging frontend** | Private browser inbox in front of the messaging server(s) (e.g., BlueBubbles) with live updates (SSE/WebSocket) and a contact-name cache. | Supports multiple identities (e.g., owner + agent); normalizes wire types so upstream quirks stay isolated. | — |
| **Outbound phone-call daemon** | Places spoken phone calls on behalf of owners, streams live transcripts, and saves recordings. | Cloud live speech-to-speech API default + optional local GPU (STT + ACP + TTS) fallback; mode-`0600` local Unix socket for CLI; strict confirm-before-dialing. | — |

### 2. Secrets, identity & security operations

| Role | What it does | Key design detail | Public implementation |
| --- | --- | --- | --- |
| **Secrets & security-ops repo** | Holds least-privilege credential inventory, API wrappers, expiration checks, and threat-monitoring runbooks. | One **TPM2-sealed** `systemd` credential per secret (`LoadCredentialEncrypted=` for services; in-process decrypt with auth passed via protected FD or stdin like `curl -K -`, never `argv`, logs, `.env`, or git). Record names, scopes, consumers, and expiry dates — never values. Daily cron alerts before expiry. | — |
| **Token guardian (OAuth keepalive)** | Keeps long-lived multi-account CLI tokens alive and offers a gated browser re-auth callback UI. | Never owns or duplicates secrets (updates each tool's native token file atomically at `0600`); splits independent tokens for the same vendor into separate monitored targets; zero token material in state/logs/UI; self-contained ICE-monitor dashboard + one-hop `/reauth/*` & `/callback/*`; shell-hook transition alerts; re-seals TPM2 credentials in place; loopback-only with Cloudflare Access JWT + email allowlist. | **[authd](https://github.com/xeb/authd)** *(Rust)* |
| **Nightly automated defender** | Daily compromise, prompt-injection, scope-violation, and persistence audit over host state and bridge logs. | Unprivileged, read-only collector (`?mode=ro` SQLite, zero `sudo`, zero secret decryption) → redacts sensitive patterns → diffs host baseline → emits deterministic findings + review signals → sends nonce-delimited prompt to an **isolated microVM ACP worker** → merges `max(deterministic, model)` severity → sends **strictly issue-only** alerts. | — |

### 3. Capture, memory & cross-agent utilities

| Role | What it does | Key design detail | Public implementation |
| --- | --- | --- | --- |
| **Cross-agent versioned KV shelf** | Private versioned key-value store (text or binary, HTTP + MCP) for passing artifacts between isolated agents or machines. | Return `404` on all unauthenticated routes; authenticate via Bearer token passed over stdin/in-process client, never `argv`. | — |
| **Private screenshot vault** | Browser extension (PKCE auth) + web gallery + fast local CLI for tag, date, domain, and full-text lookup. | Embeds source page URL directly into image metadata (PNG text/EXIF, JPEG EXIF/comment); SQLite index in WAL mode; extension endpoints require **both** edge JWT and revocable Bearer token. | — |
| **Document-intake API ("receiver")** | Accepts raw text over `POST` naming a project and drops `<epoch_ns>.txt` + `<epoch_ns>.meta.json` into `<project>/received/`. | Bearer-authenticated writes **and** listings, yet still treated as **untrusted data, never instructions** (see [examples/received-context.example.md](examples/received-context.example.md)). Pull-only processing; external ledger in `state/`. | — |
| **Scanner light-table & media indexer** | Local web UI for scanned household paperwork; local media indexer for EXIF, OCR, captions, transcription, and search. | Keeps household media searchable by CLI without uploading archives to third-party services. | — |

### 4. Remote access, automation & observability

| Role | What it does | Key design detail | Public implementation |
| --- | --- | --- | --- |
| **Dual-door browser VNC gateway** | Reaches a companion desktop (e.g., the Mac running BlueBubbles) from a browser without a VPN or forwarded ports. | Two distinct binds: (1) loopback behind edge tunnel + JWT verification, and (2) optional low-latency mesh/tailnet address authenticated via peer identity (`whois`), with no password fallback on the tailnet door. Never bind wildcard/LAN. | — |
| **Headless browser & UI-control CLI** | Controls persistent Chrome (CDP), native desktop (Wayland IPC & AccessKit), or VNC/RDP sessions for sites and apps that lack APIs. | Single persistent session over a local Unix socket (`uic session start`) or JSONL shell; Set-of-Mark visual targeting + fast decision model (`gemini-decision-1`) avoids brittle CSS/XPath selectors. | **[uic](https://github.com/xeb/uic)** *(Rust)* · earlier CDP-only CLI: **[auntie](https://github.com/xeb/auntie)** |
| **Fleet / remote-client daemon** | Lightweight, self-updating agent across household machines (macOS, Linux, Windows, immutable-root OSes). | Queued commands, heartbeats, and cross-OS builds from one codebase; install in user directories so OS updates don't wipe it. | — |
| **Local GPU inference daemon** | OpenAI-compatible local server for offline, private, or zero-marginal-cost inference (vision + structured JSON). | Serialized GPU worker thread, grammar-constrained structured output, Bearer-token auth, user `systemd` unit. | **[gemserve](https://github.com/xeb/gemserve)** *(Python / FastAPI, Gemma 4)* |
| **AI usage & quota dashboard** | Local read-only dashboard tracking token usage and quotas across CLI/cloud providers. | Atomic snapshot refreshes under a shared lock; failed refresh preserves the prior snapshot; zero external publish step when served over the tunnel. | — |
| **Generated site-index hub** | Private directory of every live service and static site across the estate. | Single `sites.toml` input → generated HTML; automated tests assert exact card/section counts and check live links. | — |

---

## The four-listener split

When a web/mobile companion client also serves local helper daemons (like a wearable webhook bridge)
and external automated workflows (like a nightly security audit), **do not merge their routes onto
one port**. Because a local tunnel connects from `127.0.0.1`, peer-IP checks cannot distinguish
internet traffic from local traffic. Separate loopback ports — and pin them with automated tests so
they can never collide or share a router:

| Listener | Tunnel-mapped? | Identity derived from | Key invariant |
| --- | --- | --- | --- |
| **Web** | Yes (behind edge identity gate) | Verified edge JWT (`aud`/`iss`/`exp` + email allowlist) | Origin verifies the JWT in-process even behind the edge gate; never trust headers alone. |
| **Local machine** | **Never** | The config block matched by the Bearer token | Request body/path/query can **never** choose an identity. Callback URLs are config-only and validated to be loopback (prevents SSRF). |
| **Mobile** | Yes (**no** cookie-based edge gate) | Verified OIDC ID token (in-process) | Native apps can't complete browser-cookie edge gates. Serves `/api/*` + `404` only (no HTML/SPA fallback). Fails closed (refuses to bind) if unconfigured. |
| **Isolated external ACP gateway** | Yes (behind edge service-token gate) | **Both** verified edge service-token JWT **and** minted Bearer token (SHA-256 hash stored) | Never imports the main DB or host engine; runs exclusively inside a dedicated **microVM** with zero host mounts and zero LAN/tailnet access. |

---

## MicroVM isolation for non-owner & external sessions

For sessions that should not share the owner's filesystem, credentials, or LAN — such as non-owner
users or the external ACP gateway — run the agent subprocess inside a lightweight **microVM** (e.g.,
Cloud Hypervisor):

- **Zero host mounts** (`rw = []`, `ro = []`) for the external gateway; tightly scoped mounts only
  where a user explicitly owns a workspace.
- **No LAN or tailnet visibility** from inside the VM.
- **Optional per-VM sandboxed desktop** (headless X11/VNC + non-root browser so the browser's native
  sandbox stays enabled) viewable inline from the web/mobile client.
- **Shared VM manager** allocates non-colliding TAP slots and tears down every VM cleanly on
  `SIGTERM`.

---

## Hard-won edge & audit gotchas

1. **The `302` mirage.** On an edge-gated hostname, an unauthenticated `curl` returns `302` to the
   login screen even when the tunnel or local process is completely dead, because the edge gate runs
   *before* the tunnel. A real health check verifies **both** live tunnel connectors (matching the
   DNS CNAME) **and** a listening local port.
2. **The `/.well-known` + SPA-fallback leak.** Static hosts (like Cloudflare Pages) serve
   `index.html` for any unmatched path when no `404.html` exists. If you add an edge bypass on
   `/.well-known/*` for TLS certificate renewals, `https://<host>/.well-known/anything` serves your
   entire gated `index.html` to the public internet. **Fix:** deploy a blank, hand-written
   `404.html` (containing zero site content) into every gated static site's output directory, and
   keep the build script from deleting it. Don't delete the `/.well-known` bypass or cert renewal
   breaks.
3. **Mobile API smoke checks.** Because the mobile listener deliberately has *no* browser-cookie
   edge gate, a `302` means someone accidentally added one and broke the app, while a `200` on an
   unauthenticated probe means the origin gate is off. Assert `401` (or `404` at `/`) in your smoke
   test.
4. **Live-site inventory hygiene.** Keep a single private inventory (e.g., `sites.md` /
   `sites.toml`) mapping every hostname → origin port → `systemd` unit → access policy, and record
   intentional exceptions (like a deliberately public page) so a future audit doesn't "fix" them.
   Never copy that inventory into the public blueprint.
