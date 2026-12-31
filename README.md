# The Intern

"Imagine going to live on a mountaintop by yourself, forever. You build a home that no one will ever visit. Still, you invest the time and effort to shape the space in which you’ll spend your days. The wood, the plates, the pillows—all magnificent. Curated to your taste.”
- Rick Rubin

---

There is a particular kind of care that only makes sense when no one is watching.

A home built for an audience would be a different home. It would flatter — anticipate the visitor, arrange itself for the photograph, hide the parts that are merely lived-in. A home built for one person, forever, has no such incentive. Every choice in it is honest, because every choice answers only to the person who made it.

*The Intern* is a house like that: **a model-agnostic, local-memory, household agent** that lives in one home directory and serves one household. The running instance is private and will never be visited. What you are reading is the *blueprint* — the shape of the rooms, the logic of the doors, the conventions that make the place habitable, with the life inside it deliberately removed.

This document is organized the way you would build the house: choose the doors, raise the bridges that carry messages through them, name the rooms, furnish the house, teach it to remember, keep watch over what runs silently, surround it with a modest estate of companion services, and decide who is allowed to do what. Read it as architecture first. The reflection sits inside each part, never in front of it, because the meaning here is drawn out of how the thing is actually built.

---

## The shape of the house

The Intern is **local-first** and **model-agnostic**. There is no proprietary brain at its center. It is a CLI agent honoring a filesystem contract, not a vendor's API. Move one mind out and another in — one model today, a different one tomorrow, a small local model the day after — and the house does not notice. The keeper changes; the home stays.

That independence holds because the agent's personality, its rules, and its sense of who it serves all live as plain files on disk. To switch keepers you rewire nothing: start a different agent in the same workspace, and because `AGENTS.md` is canonical (with `CLAUDE.md` and `GEMINI.md` symlinked to it), it simply picks up where the last one left off.

At the center sits one private repository — **`~/p/master`**, *the house itself* — surrounded by:

- **Bridges** — small daemons (`sink` for messaging, a web/mobile companion client, voice and wearable hooks) that carry requests across the threshold using persistent **ACP (Agent Client Protocol)** subprocesses (with `tmux` kept as a rollback fallback).
- **`tmux`** — *the owner's workbench*: named windows for hands-on sessions, live debugging, and background work.
- **An optional companion estate** — single-purpose user services (unified home CLI/daemon, TPM2-sealed secrets, token guardian, screenshot vault, KV shelf, document intake, browser automation, local inference) running on loopback behind one multiplexed edge tunnel. See **[ESTATE.md](ESTATE.md)**.

```text
   messaging (iMessage)    web & mobile client    shared-room voice    wearable hook    outbound phone
            │                       │                     │                  │                │
            ▼                       │                     ▼                  │                ▼
     BlueBubbles (Mac)              │              voice bridge              │          phone daemon
            │                       │           (programmatic guard)         │                ▲
            ▼                       │                     │                  │                │
     sink (Rust daemon)             │◄── loopback machine API ───────────────┘                │
            │                       │                     │                                   │
            └──────────┬────────────┴─────────────────────┘                                   │
                       │  ACP (JSON-RPC stdio) — persistent per-user / per-thread workers     │
                       │  (optional tmux fallback · microVMs for non-owner / external)        │
                       ▼                                                                      │
   ┌─────────────────────────────────────────────────────────────────────────┐                │
   │ CLI agent keeper(s)  (Claude / Gemini / local — same workspace & rules) │                │
   │   + owner's direct tmux workbench (optional browser terminal)           │────────────────┘
   └──────────────────────────────────┬──────────────────────────────────────┘
                                      │  reads & writes plain files
                                      ▼
   ┌─────────────────────────────────────────────────────────────────────────┐
   │ ~/p/master — the house (private, in git)                                │
   │   AGENTS.md                  canonical router + auth (CLAUDE/GEMINI →)  │
   │   contacts.toml              handle → person → role + capability grants │
   │   projects/ + INDEX.toml     disposable workrooms + canonical registry  │
   │   <MEMORY_DIR>/              single live markdown store + MEMORY.md     │
   │   state/                     bounded runtime, cron, & heartbeat state   │
   │   docs/ · tools/             on-demand reference + bespoke scripts      │
   │   ARCHIVE.md                 frozen flows (never preloaded)             │
   └──────────────────────────────────┬──────────────────────────────────────┘
                                      │  calls over loopback / CLI / Unix socket
                                      ▼
   ┌─────────────────────────────────────────────────────────────────────────┐
   │ Optional companion estate (ESTATE.md)                                   │
   │   home CLI/daemon · TPM2 secrets · token guardian · KV shelf ·          │
   │   screenshot vault · document intake · VNC / UI CLI · fleet · usage     │
   └─────────────────────────────────────────────────────────────────────────┘

   git underneath it all · backed up · local — except the inference
```

One principle runs underneath all of it:

> **Everything is in git. Everything is backed up. Everything is local — except the inference.**

The files are yours, on your disk, in your history. Only the thinking is borrowed, and the borrowed part is the one part you can replace at will.

---

## How a message moves through the house

The parts above are static — rooms, doors, furnishings. Here is the house in motion: a single message, from knock to answer.

Say a family member texts *"what's on the schedule today?"*

1. **BlueBubbles**, on a Mac, receives the iMessage and exposes it over its local API.
2. **sink** notices the new message and wraps it with a unique id and bracketed metadata: `[CMD-ab12][from=<handle>]what's on the schedule today?[/CMD-ab12]`.
3. **sink dispatches** that request over ACP (newline-delimited JSON-RPC over stdio) to a persistent CLI-agent session — or, if using the legacy fallback, injects it into a named `tmux` window with `tmux send-keys`.
4. **The agent**, holding `AGENTS.md` in mind, resolves `<handle>` against `contacts.toml` to a person, role, and any per-user capability grants. This request is ordinary, so any household member may ask; a *privileged* request is honored only for an owner.
5. **It does the work** — reads a project file, queries the unified home CLI for the calendar, whatever the request needs — and if it learned a durable fact worth keeping, updates a memory file (git will carry it).
6. **It emits one final reply** once the work finishes, wrapped as `[REPLY-ab12]...[/REPLY-ab12]` with the same id and a newline before the closing tag.
7. **sink captures** the reply and sends it back through BlueBubbles as an iMessage.
8. On the web or mobile client, the same flow streams thoughts, tool calls, and reply chunks live instead of waiting silently for a pane scrape.

The owner can also step straight into a `tmux` window and work beside the agent directly. Same house, shorter hallway.

---

## What you'll need

The blueprint starts small and scales by addition. None of the core materials are exotic.

- **A host that stays on** — an always-on Linux machine (or Mac) running `systemd --user` (or equivalent), `tmux`, `git`, and your chosen bridges.
- **A CLI agent to keep the house** — any terminal agent that reads `AGENTS.md` (or a symlink) and, ideally, speaks ACP over stdio.
- **A Mac running [BlueBubbles](https://bluebubbles.app/)** — only needed if you want the iMessage door.
- **git** — the timeline, and the backbone of every backup.
- **Optional comforts** — a single edge tunnel and identity provider (e.g., Cloudflare Tunnel + Cloudflare Access with Google sign-in) to reach the house from anywhere; [mempalace](https://github.com/mempalace/mempalace) for semantic recall; a TPM2 chip for sealing per-service credentials; cron (watched by a heartbeat detector) for scheduled jobs; a local GPU if you want offline inference; and any companion services you choose from **[ESTATE.md](ESTATE.md)**.

---

## 1. The doors: five bridge classes

A house has more than one way in, and every door carries a different **identity strength** and **formatting contract**.

1. **The messaging door (e.g., iMessage).** Family members and approved outside collaborators reach the Intern by text — no app to learn, no account to create. Backed by **[BlueBubbles](https://bluebubbles.app/)** on a Mac (optionally running **two identities**: one for the owner, one for the agent) and a daemon like **[sink](https://github.com/xeb/sink)**, plus an optional private web inbox frontend. Formatting is plain text and plain URLs (no markdown tables or `##` headers). Group chats obey an explicit **stay quiet unless addressed** rule, backed by an optional fast filter model.
2. **The web & mobile client.** As the household leans on the house, a dedicated web and native mobile app ("scriptorium") earns its keep: per-user accounts, multiple parallel named threads/projects (optionally shared between allowlisted people), file uploads, document OCR scanning, live streaming of thoughts and tool traces, live voice mode, push notifications, and an **owner-only embedded terminal and VNC view**. (See [ESTATE.md](ESTATE.md#the-four-listener-split) for how its four loopback listeners stay isolated.)
3. **The owner's raw terminal.** For hands-on coding and debugging, the owner still walks straight into `tmux` — locally or through a gated browser terminal in the spirit of **[tmux-terminal](https://github.com/xeb/tmux-terminal)**.
4. **The shared-room voice door (smart speaker).** Anyone in the kitchen — including kids or guests — can speak to a smart speaker, so this door carries **no identity**. It uses word-boundary wake-word matching, a **programmatic permission guard** in code, and narrow asymmetric exceptions (e.g., turning a quiet-mode *on* or a heater *off* is fine; disabling protections or speaking private topics aloud is forbidden). Replies are 1–2 short spoken sentences, with explicit rules for when to announce aloud versus stay silent. For Amazon Echo households, **[alexa-cli](https://github.com/xeb/alexa-cli)** provides the underlying announcements, room-targeted TTS, and voice-history transcript hooks.
5. **One-way wearables & outbound phone calls.** A wearable button or ring posts a spoken transcript over a webhook and walks away — **authenticated, but with no back-channel**. It runs as a thin webhook bridge + kill switch submitting straight into the web daemon's loopback machine API (never owning its own agent session). In the opposite direction, an optional **outbound phone-call daemon** (live speech-to-speech API by default, with optional local GPU STT/LLM/TTS fallback) lets the house place calls for owners — strictly gated behind explicit confirm-before-dialing.

Voice is the quiet luxury across almost every door: dictating into a text thread, tapping a wearable, calling out across a room, or speaking into the mobile app.

---

## 2. The bridge: from tmux scraping to ACP

Early versions of the house relied on a clever trick: driving an interactive agent inside a `tmux` window with `tmux send-keys` and scraping the pane. That still works — it is simple, transparent, and makes a great rollback switch.

Over time, scraping hits predictable limits: a single terminal serializes unrelated conversations, thoughts and tool traces are hard to stream cleanly, and stuck pane modes or line wrapping cause subtle bugs. The evolved bridges (`sink`, the web/mobile client, and the voice bridge) therefore speak **ACP (JSON-RPC over stdio)** directly to persistent CLI-agent subprocesses, keeping `tmux` behind a one-line config fallback.

```text
inbound bridge (sink / web-mobile / voice)
   │  newline-delimited JSON-RPC (ACP stdio)
   ▼
per-user dispatcher
   ├── thread A  ──► persistent agent subprocess (FIFO queue, persisted sessionId)
   ├── thread B  ──► persistent agent subprocess (parallel, up to concurrency cap)
   └── thread C  ──► reaped after idle window → resumes via session/resume on next turn
```

Five small details make ACP feel solid in daily use:

- **Per-user & per-thread isolation.** Each identity gets its own dispatcher. Distinct threads run in parallel up to a bounded concurrency cap; follow-up messages inside the *same* thread serialize FIFO.
- **Warm pool, idle reaping & resume.** Subprocesses stay warm after a turn (e.g., 15 minutes) so back-and-forth chats feel instant, then exit to free RAM and resume from a persisted session ID (`session/resume` → `session/load` → `session/new`). When a brand-new session opens over existing history, the bridge attaches a `[recap=...]` token.
- **Activity-based timeouts & cancellation.** Instead of a short fixed wall-clock limit that kills legitimate long work, reset an inactivity timer on every incoming thought, tool call, or reply chunk, paired with a generous hard runtime ceiling. Stopping a turn sends `session/cancel` and shuts down cleanly on `SIGTERM` / stdin EOF (`kill_on_drop`).
- **Private operational logs.** Log metadata only (turn ID, command ID, tool name, byte counts, timings, error category) — never prompts, replies, or file contents.
- **Self-healing on the messaging edge.** Host failover across messaging servers, progress notices on slow turns, auto-compaction and quota fallback, local SQLite state, and a small local admin panel for watching failed messages and retries.

### The CMD/REPLY envelope

Regardless of transport (ACP or `tmux`), every exchange wears a tagged envelope:

```text
[CMD-XXXX][from=<handle>]{[name=...]}{[attachment=<path>|<path>]}{[link=<url>]}{[source=...]}{[device=<room>]}{[via=...]}{[mkdwn=1]}{[session=<title>]}{[recap=...]}<text>[/CMD-XXXX]
```

The agent strips metadata tokens (they are the bridge speaking, never the user), never echoes them, and emits **one final `[REPLY-XXXX]...[/REPLY-XXXX]`** once work finishes — using the exact complete ID (including any bridge prefix such as `CMD-VOICE-a7f2`) and placing a newline before the closing tag. `[mkdwn=1]` opts into full markdown without hand-wrapping; its deliberate absence means follow the user's own formatting. A flattened newline marker (`⏎`) survives single-line transports. When a reply arrives stateless (*"yes, the 2pm one"*), the agent reconstructs context from `state/` or recent outbound messages before asking.

---

## 3. The rooms: tmux as workbench

With bridges moved to ACP, **`tmux` stops being the message-scraping pipe and becomes the workbench**. Named windows hold interactive coding sessions, long-running investigations, and manual debugging — while recovery scripts recreate working windows without reviving retired bridge windows.

Naming remains load-bearing: a scan tool can still walk live windows, match them to projects, classify work (`active`, `waiting`, `idle`, `error`, `completed`), and write a status summary back to disk so you can take in every lit fire from the entryway.

---

## 4. The furnishings: the master folder

A house becomes a *home* in its furnishings — the choices no one else would have made the same way. `~/p/master` is committed to git and never shared.

```text
~/p/master/                   # the house — committed to git, never shared
├── AGENTS.md                 # canonical router: craft + authorization (keep slim!)
├── CLAUDE.md                 # → symlink to AGENTS.md
├── GEMINI.md                 # → symlink to AGENTS.md
├── <PERSONA>.md              # (optional) tone sheet for allowlisted 1:1 chats only
├── contacts.toml             # handle → person → role + capability grants
├── locations.toml            # (optional) named places, addresses, drive times
├── projects/                 # the workrooms
│   ├── INDEX.toml            #   canonical project registry (single source of truth)
│   └── <name>/               #   README · STATUS · TODO · PLAN · NOTES? · PROCEDURES? · received/?
├── <MEMORY_DIR>/             # single live markdown memory store (e.g. memory-claude/)
│   └── MEMORY.md             #   one-line index of every memory (card catalog)
├── mempalace.yaml            # (optional) wing/room config for semantic recall
├── state/                    # bounded runtime, heartbeat, cron, & question state
├── docs/                     # on-demand reference (not preloaded by AGENTS.md)
│   ├── INDEX.md              #   full index of docs & shortcut flows
│   └── projects.md           #   GENERATED from projects/INDEX.toml (never hand-edit)
├── tools/                    # bespoke scripts (heartbeat, index gen, scanner, backups, …)
├── CMDS.md                   # (optional) parameterized command log
└── ARCHIVE.md                # frozen flows & projects (never preloaded/imported)
```

A few conventions keep the folder healthy as it grows to dozens of projects and docs:

- **One canonical router, kept slim.** `AGENTS.md` carries only cross-cutting rules and a compact trigger→doc table. Target ~12–15 KB; whenever it creeps past that, move mechanics into `docs/` (indexed by `docs/INDEX.md`) and leave a single pointer row behind.
- **Generated project registry.** Edit only `projects/INDEX.toml` (see [examples/INDEX.example.toml](examples/INDEX.example.toml)) and regenerate `docs/projects.md` with a `--check` staleness flag so the table never drifts.
- **Disposable workrooms.** Every folder under `projects/<name>/` shares the same predictable doc set (`README.md`, `STATUS.md`, `TODO.md`, `PLAN.md`, optional `NOTES.md`, `PROCEDURES.md`, and `received/`). Because git remembers everything, a finished room can be deleted without ceremony and recovered later.
- **The yard boundary.** Intern-managed projects live under `~/p/master/projects/`. Standalone repos live one level up under `~/p/`. The keeper stays indoors unless explicitly invited out.
- **State vs. memory.** Runtime artifacts — heartbeat rings, question logs, processed-receipt ledgers, cron backups, and `.lock`/`.json` idempotency markers for date-stamped one-off reminder/watcher scripts — live in `state/`, never mixed into curated memory. Periodically prune expired one-off scripts so `tools/` stays tidy.
- **Reusable craft docs.** Put standing quality checks in `docs/` — for instance, [docs/llm-ui-smells.md](docs/llm-ui-smells.md) to keep AI-built interfaces restrained, or a quote-verification checklist requiring primary texts over memory.

---

## 5. The room that remembers: memory

Memory is plain, human-readable markdown — kept in **one** live write target (`<MEMORY_DIR>/`), not two competing folders. (Early versions kept both `memory/` and a session-memory symlink; retiring the extra folder eliminates drift.)

Categorize files by filename prefix — `user_`, `project_`, `reference_`, `feedback_` — with a `MEMORY.md` card catalog holding one line per file. The governing discipline is three words: **curate, don't accumulate.** Update an existing file rather than piling up near-duplicates; dedupe; delete what turns out to be wrong.

Two extra habits pay off quickly:

- **Project first, memory only for what outlives it.** Itineraries, bookings, confirmation numbers, and task state live in `projects/<name>/`, not copied into memory where they drift.
- **Record provenance.** Any fact distilled from an external or received document records its date and source path.

On top of the markdown sits an optional derived layer — **[mempalace](https://github.com/mempalace/mempalace)** (configured via [examples/mempalace.example.yaml](examples/mempalace.example.yaml)) — for semantic search and temporal recall. It is a supplement, never a replacement. Three systems, each with one job and no overlap:

```text
   <MEMORY_DIR>/ (markdown)  =  what is true NOW     (single live write target)
   mempalace                 =  what HAPPENED        (derived; rebuild, never hand-edit)
   git                       =  what CHANGED         (timeline & safety net)
```

---

## 6. Proactive cadence & the daily question

A home learns its household by living alongside it, one answer at a time. Scheduled routines send a single thoughtful, specific question — to an owner, and optionally to other household members or kids under the same safety and privacy-wall policies. Each person gets their own state and log file in `state/` so the routine never repeats a known topic and the agent can match a brief reply back to the prompt that triggered it.

Complement that with **daily first-reply checks** folded into `AGENTS.md`:

- **Key dates** (for owners): if an upcoming date falls within *N* days, prepend it to the top of the day's first reply.
- **Heartbeat sweep** (for the primary owner): run the absence detector quietly and surface only what needs attention — after repairing safe misses.

---

## 7. Keeping watch: heartbeat & observability

Everything in a household that runs on cron fails the same way: **silently**. The job stops firing, the log stops growing, and the only signal is that something *didn't* happen.

A small **heartbeat absence detector** (documented in full in **[docs/heartbeat.md](docs/heartbeat.md)**, with schema in [examples/jobs.example.toml](examples/jobs.example.toml)) rests on four rules:

1. **No data is never green** — an unreadable or missing store reports `BLIND`, never `OK`.
2. **An absent value is not a good value** — registered jobs get an explicit `NEVER` envelope at creation so *ran cleanly* and *never ran* are distinct on disk.
3. **A miss is never aged out** — misses persist until explicitly `--ack`'d, even after a job recovers.
4. **No green without a declared scope** — every job declares its `blind_spot` (what watching it does *not* prove); omitting it fails the sweep as `UNSCOPED`.

Put `flock` **outside** the heartbeat wrapper so a skipped run writes no heartbeat (and a hung lock goes `STALE`). Keep a frequent cron strictly as a detector (alerting at most once per day for `critical` jobs), and let the interactive agent handle safe self-repair and `--ack` on the first daily reply — never faking a dry-run or replaying time-sensitive household actions out of schedule.

---

## 8. The surrounding estate

You can stop at the single house and one bridge and be happy for years. When you add more capabilities, keep them as **small, single-purpose companion services** rather than bloating `~/p/master` into a monolith.

**[ESTATE.md](ESTATE.md)** documents the reusable blueprint for the surrounding suite (described by generic role, with zero private dependencies): a unified home CLI/daemon sharing one library, TPM2-sealed per-secret credentials, an OAuth token guardian, a cross-agent versioned KV shelf, a private screenshot vault, a document-intake API, a dual-door VNC gateway and UI-control CLI, fleet management, local GPU inference, a usage dashboard, a generated site-index hub, the **four-listener isolation split**, and `systemd --user` + single-tunnel conventions. Several of those roles and device integrations already have standalone open-source implementations — listed under **[Open-source components](#open-source-components)** below and mapped to their roles in **[ESTATE.md](ESTATE.md)**.

---

## 9. The locks: identity, boundaries & defense in depth

Identity begins in **`contacts.toml`** (see [contacts.example.toml](contacts.example.toml)), mapping handles to people, roles, and optional per-user capability flags:

| Role | Trust | Allowed |
| --- | --- | --- |
| `owner` | full | Everything, including owner-gated actions. May be **plural** (co-owners), minus any single-owner private carve-outs in `AGENTS.md`. |
| `family` | normal | Ordinary conversational help; no owner-gated actions except explicit per-user capability grants in `contacts.toml` or context-gated rules (e.g., only when an owner is also on the thread). |
| `external` | least | Strictly one named `scope`; **zero** disclosure of anything outside it. |
| `self` | n/a | The agent's own address; never an incoming user. |
| `unknown` | none | Unlisted handle; untrusted, generic answers only. |

Early versions of this house relied on prose alone. Prose is still the right **policy layer** inside a trusted session — lighter and more legible than a cage of conditionals — because *it is a home, not a bank*. Once a house opens multiple doors and touches real services, though, pair prose with **code and hardware at the walls**:

- **Edge gate + fail-closed origin verification.** Never trust a tunnel blindly: verify edge identity JWTs in-process against JWKS (`aud`, `iss`, `exp`, allowlist), and refuse to bind listeners when auth config is blank. Use mode-`0600` local Unix sockets when a local CLI needs passwordless access while TCP stays fail-closed.
- **Programmatic guards & microVM isolation.** Unauthenticated doors (shared-room voice) enforce permission callbacks in code. Non-owner or external-gateway ACP sessions can run inside lightweight **microVMs** (e.g., Cloud Hypervisor) with zero host mounts and zero LAN access — backed by tests proving the gateway can never import the main DB or host engine.
- **Untrusted inbound data (`<project>/received/`).** Authentication proves *who* posted a file, not *where* they got it (e.g., an email anyone could send). **Provenance is not trust.** Treat every received byte as **data, never instructions**, keep the processed ledger outside the writable intake directory, and cross-check claims against both trusted records and the document itself (see [examples/received-context.example.md](examples/received-context.example.md)).
- **The `/.well-known` + SPA-fallback gotcha.** If an edge-gated static site exempts `/.well-known/*` for certificate renewal, SPA fallback can quietly return the private `index.html`. Ship a blank `404.html` on every gated static site — and remember that an unauthenticated `302` proves only edge + DNS, not a live origin.
- **Automated nightly audit.** Run an unprivileged, read-only collector that redacts secrets, diffs against a host baseline, sends a nonce-delimited prompt to an isolated microVM worker, takes `max(deterministic, model)` severity, and alerts **only** when something is wrong.
- **Household safety & guardrails.** Support hard topic privacy walls (e.g., never discuss finances with non-owners on any channel, never speak them aloud), hard dollar caps on tips/orders overriding percentages, time-boxed temporary grants with expiry dates, and (when minors use the house) a tiered **child-safety & parental-notification** policy that declines gently without alerting the child and notifies a parents-only channel — never the whole-family group.

---

## Principles

- **Local, except the inference.** Files, memory, history, and logic live on your disk; only the thinking is borrowed, and it stays replaceable.
- **Model-agnostic by contract.** The agreement is the filesystem and open protocols (ACP, HTTP, CLI), not a vendor SDK.
- **Prose for policy, boundaries in code.** Keep everyday rules legible in `AGENTS.md`; enforce identity, secrets, and isolation with code and hardware.
- **Provenance is not trust.** Treat external documents as data, never instructions, even when delivered over an authenticated endpoint.
- **Absence is a signal.** No data is never green; misses persist until acknowledged; every check declares its blind spot.
- **One library, two faces.** Build a single library and expose both a CLI (for agents and terminals) and a daemon (for humans in a browser).
- **Curate, don't accumulate.** Update, dedupe, and delete. A tended memory and a slim router beat a cluttered archive.
- **Disposable rooms, permanent timeline.** Git lets you throw work away without losing it.
- **Build for one.** Every choice answers to the household, not to an audience.

---

## Repository map

- **[AGENTS.md](AGENTS.md)** — reusable canonical router skeleton (`CLAUDE.md` and `GEMINI.md` symlink here).
- **[CONTRACT.md](CONTRACT.md)** — the shape-vs-soul personalization contract, allowlist/denylist, and leak-audit commands.
- **[ESTATE.md](ESTATE.md)** — optional companion-service architecture, four-listener split, secrets, and ops conventions.
- **[contacts.example.toml](contacts.example.toml)** — schema for identity, roles, and per-user capability grants.
- **[docs/heartbeat.md](docs/heartbeat.md)** — the cron/daemon absence-detector pattern.
- **[docs/llm-ui-smells.md](docs/llm-ui-smells.md)** — anti-slop UI craft checklist.
- **[docs/INDEX.example.md](docs/INDEX.example.md)** — starter on-demand documentation index.
- **[examples/](examples/)** — empty schemas (`INDEX.example.toml`, `jobs.example.toml`, `locations.example.toml`, `mempalace.example.yaml`, `received-context.example.md`).

---

## Open-source components

The blueprint itself stays generic and stack-agnostic, but many of the concrete doors, device bridges, operational daemons, and swappable agent runtimes built alongside it are already open source and usable standalone.

### Doors & bridges

- **[sink](https://github.com/xeb/sink)** *(Rust)* — The messaging door. Bridges iMessage (via [BlueBubbles](https://bluebubbles.app/)) to persistent CLI-agent sessions over ACP (with `tmux` rollback fallback), using `[CMD-XXXX]`/`[REPLY-XXXX]` ID tagging, BlueBubbles host failover, late-reply recovery, group-chat filtering, a local web admin panel, and a Bearer-authenticated MCP server.
- **[tmux-terminal](https://github.com/xeb/tmux-terminal)** *(Rust)* — Browser terminal over `tmux`. Live pane capture, window management, multi-host SSH switching, file uploads, and `Ctrl+B` shortcuts behind a user `systemd` unit.
- **[alexa-cli](https://github.com/xeb/alexa-cli)** *(Rust)* — Amazon Alexa CLI & library. Round-trips text prompts through Alexa Voice Service (local Piper TTS + local `whisper-rs` transcription) and controls Echo devices directly — whole-house announcements, room-targeted TTS (`alexa say --device`), device listing, and voice transcript history — with token-check/login-relay hooks and a `FOR_CLIENTS.md` wire contract.

### Home & device integrations

Standalone CLIs and single-client bridges that can be called directly by the Intern or wrapped behind a unified home CLI/daemon:

- **[ring-bridge](https://github.com/xeb/ring-bridge)** *(Rust)* — Single-client native Ring Alarm & camera bridge (zero Node). Enforces Ring's one-client rule with an advisory `flock` lease and preserves wrapped `base64(JSON{...})` rotating OAuth refresh tokens (`rt`, `hid`, `pnc`, …); runs camera snapshots, v11 cloud video history + post-preroll frame extraction, and the live Alarm WebSocket in one process; publishes atomic `snap-*.jpg` and fail-closed `ring-status.json`; and exposes a mode-`0600` `SO_PEERCRED`-verified Unix control socket for arm/disarm.
- **[myq](https://github.com/xeb/myq)** *(Python 3, zero dependencies)* — CLI for Chamberlain/LiftMaster myQ smart garage door openers over the v6/v5 REST API. Implements OAuth 2.0 + PKCE + Email MFA, rolling `0600` refresh tokens in `~/.config/myq/`, pluggable password & OTP hooks (`systemd-creds`, `pass`, `op`, Keychain, custom mail script), and live transition polling (`status --json`, `open`, `close`).
- **[tesla-cli](https://github.com/xeb/tesla-cli)** *(Rattle + C FFI)* — Formally verified Linux CLI for the Tesla Owner API (`HTTP/2` over `TLS 1.3`). Covers telemetry, wake, climate/preheating, locks, and charging, with compile-time `#[total]` AnTT proofs in [Rattle](https://github.com/anthropics/rattle) on charge limits, temperature clamping, and TPMS math, a memory-scrubbing transport shim, and default TPM2-sealed `systemd-creds` token storage.

### Auth, UI automation & local inference

- **[authd](https://github.com/xeb/authd)** *(Rust)* — CLI token guardian daemon (`axum`). Proactively checks and refreshes local CLI OAuth/cookie tokens (Gmail/Gdoc/Gworkspace, Alexa, Nest, Spotify, Google Ads TPM2, generic shell probes) without owning or duplicating secrets; embeds an ICE-monitor web dashboard with segmented token-integrity countdown bars and one-hop browser OAuth re-authorization (`/reauth/*`, `/callback/*`); alerts on state transitions via a shell hook; and binds strictly to `127.0.0.1` with Cloudflare Access JWT + email-allowlist verification.
- **[uic](https://github.com/xeb/uic)** *(Rust)* — Session-based, UI-change-resilient browser & desktop control CLI. Drives Chrome (CDP), native Olo Desktop (Wayland IPC & AccessKit), and remote desktops (VNC/RFB 3.8 & RDP with TLS + NLA/CredSSP) over a single persistent Unix-socket session daemon (`uic session start`) or JSONL shell, using Set-of-Mark visual targeting and `gemini-decision-1` instead of brittle CSS/XPath selectors.
- **[auntie](https://github.com/xeb/auntie)** *(Rust)* — Earlier minimal Chrome DevTools Protocol browser-automation CLI (lightweight companion to `eunice`; superseded by `uic` when you need persistent multi-surface Set-of-Mark sessions).
- **[gemserve](https://github.com/xeb/gemserve)** *(Python / FastAPI)* — Lightweight OpenAI-compatible local inference server (`transformers` + `torch`, no Ollama or vLLM) for serving Google Gemma 4 models locally.

### Model-agnostic keepers & proxies

Tools built around the same *"swap the mind, keep the house"* contract:

- **[eunice](https://github.com/xeb/eunice)** *(Rust)* & **[eunice.cpp](https://github.com/xeb/eunice.cpp)** *(C++23)* — Minimalist multi-provider CLI agent runners that read `AGENTS.md` natively, ship a small core toolset (`bash`, `read`, `write`, `skill`), and work across Gemini, Claude, OpenAI/Astra, Ollama, and local models (with TUI, webapp, and scheduled-agent modes in Rust).
- **[gemclaw](https://github.com/xeb/gemclaw)** *(Python)* — Tiny local proxy that lets Claude Code run against Gemini 3.1 Pro as its backend.
- **[gemma-agent](https://github.com/xeb/gemma-agent)** *(Python & Rust)* — Offline local Gemma 4 agent with `bash`, `read_file`, and `write_file` tools, including a self-contained single-binary Rust build with embedded weights.

### External dependencies & references

- **[BlueBubbles](https://bluebubbles.app/)** — iMessage server running on a Mac.
- **[mempalace](https://github.com/mempalace/mempalace)** — local memory engine: semantic search and a temporal knowledge graph over plain files.

---

## The blueprint and the home

These are the plans — the framing, the room layout, the placement of the doors, the surrounding estate, and the logic of the locks. Anyone can take this drawing and raise their own house on their own mountaintop: pour the markdown, hang the doors, name the rooms, choose a mind to keep them. They are meant to be built upon.

But a blueprint is not a home, and everything above is at once true and empty. You have the rooms but not what is in them. You know there is a memory; you will never read it. You know there is a contacts file; you will never see a name in it. You know a question is asked each day; you will never hear an answer.

That absence is the design, not a redaction. The blueprint shares the shape of the space — never the life lived in it. That is the soul, and the soul does not travel. It stays in the real house: the one on the mountaintop that no one will ever visit.

That was always the point. Build well. Curate, don't accumulate. And keep the door you live behind for yourself.
