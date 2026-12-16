# The Personalization Contract

*This is the rule that lets the blueprint and the home stay separate forever.*

The README explains the idea: there are two things, the **blueprint** and the **home**, and they must never blur. This file makes that idea operational. It is the contract every change must pass before it moves between the two.

---

## Two repositories, one boundary

There are two instances of this design, and they are not the same kind of thing.

- **The template** (`the_intern`, this repo) — the *shareable skeleton*. The framing, the room layout, the conventions, the empty schemas, and the generic service-suite patterns. It is meant to be cloned, read, and built upon by anyone. It contains no life.
- **The master** (`~/p/master`, private, never published) — the *private overlay* laid over that skeleton, plus its private companion repos and runtime state. The real instructions, the real people, the real memory, the real projects, and the real infrastructure. It is never shared.

The template is **SHAPE**. The master is SHAPE **plus** SOUL. The whole job of this contract is to keep those two ledgers honest:

> **Back-port shape. Never soul.**

When the master's *structure* improves — a cleaner section in `AGENTS.md`, a new doc convention, a heartbeat check pattern, a tighter security boundary — that improvement is **shape**, and it should flow *back* into the template so the blueprint stays current. When the master's *content* grows — a new contact, a memory about a real person, a project holding a real trip, a live subdomain table — that is **soul**, and it must **never** leave the master. Not in a commit, not in an example, not in a comment, not in a screenshot.

The arrow runs **one way only**:

```text
   master (~/p/master) + private suite     template (the_intern)
   SHAPE + SOUL                            SHAPE only
        │                                       ▲
        │   back-port SHAPE  ───────────────────┘
        │   (structure, conventions, schemas)
        │
        └─ SOUL stays here. Forever.
           (real people, real memory, real secrets,
            real projects, real hosts/state)
```

There is no reverse arrow carrying soul out. The template improves the master only by being a clean reference; the master improves the template only by donating structure stripped of all content.

---

## The line, stated plainly

**SHAPE** is anything that would be *equally true in someone else's house*. The shape of a room is the same whether you or a stranger lives in it. If a change describes *how the house is built* — its conventions, its skeletons, its empty forms, its architectural patterns — it is shape, and it belongs in the template.

**SOUL** is anything that is *true only in this house*. The people, the memories, the specifics of a real life, and the exact addresses of the machines and services running it. If a change describes *who lives here, where their things run, or what they did* — a name, a number, a hostname, a habit, a trip, a secret — it is soul, and it stays in the master.

A one-line test for any line of any file:

> *Would this be just as correct in a stranger's clone of the repo?*
> Yes → shape, may be back-ported. No → soul, must never leave.

---

## Allowlist: what counts as SHAPE

These are the things that may be back-ported from master (and companion services) to the template. The rule for each is the same — keep the *form*, remove the *content*.

- **`AGENTS.md` structure & symlinks** — the canonical `AGENTS.md` with `CLAUDE.md` / `GEMINI.md` symlinks, the slim-router discipline, section headings, instruction patterns (shortcuts, protocols, trigger→doc router, child-safety policy skeleton), and the unimported `ARCHIVE.md` convention. Back-port the skeleton and generic prose only. Strip every real path, handle, cap, persona name, or preference that reveals a fact about the owner.
- **`docs/` & `FOR_CLIENTS.md` conventions** — keeping on-demand reference notes in a closet rather than preloaded, the `docs/INDEX.md` pattern, one-topic-per-file shape, and the `FOR_CLIENTS.md` wire-contract convention across companion repos. Generic craft docs (e.g., `docs/llm-ui-smells.md`, generic quote-verification checklists) and public-API patterns may be back-ported after scrubbing every private example.
- **Projects doc-set & registry schema** — the predictable per-project layout (`README.md`, `STATUS.md`, `TODO.md`, `PLAN.md`, optional `NOTES.md`, `PROCEDURES.md`, `received/`), plus the canonical `projects/INDEX.toml` → generated `docs/projects.md` pattern (as `examples/INDEX.example.toml` with fake entries).
- **`contacts.toml` & `locations.toml` SCHEMAS** — the `[[contact]]` and `[[location]]` table shapes, field names (`name`, `role`, `handles`, `work_email`, `group`, `scope`, generic boolean flags; `match`, `address`, `drive_min`, `members`, `source`), and role vocabulary (`owner` / `family` / `external` / `self` / `unknown`). Back-ported as `*.example.toml` with obvious placeholders only.
- **Memory taxonomy** — the single live markdown store (`<MEMORY_DIR>/`), filename-prefix categories (`user_`, `project_`, `reference_`, `feedback_`), `MEMORY.md` one-line-index pattern, `mempalace.yaml` wing/room layout (`examples/mempalace.example.yaml`), the project-vs-memory routing rule, and "curate, don't accumulate." Never back-port a real memory file.
- **CMD/REPLY protocol & bridge patterns** — the wire format (`[CMD-XXXX]…[/CMD-XXXX]` / `[REPLY-XXXX]…[/REPLY-XXXX]`), bridge-prefixed IDs, daemon-injected metadata tokens (`from=`, `name=`, `attachment=`, `link=`, `source=`, `device=`, `via=`, `mkdwn=1`, `session=`, `recap=`, `⏎`), the ACP subprocess lifecycle (per-user/per-thread isolation, idle reaping, resume, activity timeouts), and the bridge-class table (using placeholder handles).
- **Companion-suite & security patterns (`ESTATE.md`)** — generic architectural roles (unified home CLI/daemon, TPM2-sealed secret store, token guardian, KV shelf, screenshot vault, document-intake API, dual-door VNC gateway, UI-control CLI, fleet client, local inference daemon, usage dashboard, generated hub index), the four-listener split, `systemd --user` + single-tunnel conventions, fail-closed JWT checks, programmatic voice guards, microVM isolation, `/.well-known` + `404.html` static-hosting gotcha, and the nightly automated security-audit pattern. Strip all private repo names (unless intentionally public and scrubbed), domains, ports, and hostnames.
- **Operations & state schemas** — the `state/` directory convention, `docs/heartbeat.md` absence-detector pattern (four rules, verdicts, `flock` placement, bounded storage, self-repair workflow, `examples/jobs.example.toml`), the idempotent reminder/watcher pattern, the `received/` untrusted-input flow and `received_processed.toml` ledger schema (`examples/received-context.example.md`), and multi-member daily-question loops.

If a candidate change is not on this list and not obviously a generic structural improvement, treat it as soul until proven otherwise. The default is *stay*.

---

## Denylist: what is SOUL and never leaves master

These never appear in the template, in any form — not abbreviated, not anonymized "just a little," not in a comment, not in a worked example, and not in commit history.

- **Real contacts & grants** — actual names, phone numbers, emails, handles, group-chat IDs/GUIDs, scopes, real capability-grant assignments, temporary grants, or any flag that identifies a real person (including in `contacts.example.toml`).
- **Real locations & schedules** — `locations.toml` entries (addresses, drive times, venues), `key_dates.toml`, calendars, and daily-question questions or answers.
- **Memory & semantic data** — every real memory file under `<MEMORY_DIR>/`, the real lines of `MEMORY.md`, any retired memory folder, and the derived semantic-search / knowledge-graph store.
- **Runtime state & archives** — everything under `state/` (heartbeat logs/misses, question logs/state, reminder/watcher state, `received_processed.toml` entries, cron backups, signatures), `ARCHIVE.md` entries, and unparameterized `CMDS.md` history.
- **Inbound received context** — files and `.meta.json` sidecars under `<project>/received/` (source IPs, user agents, inbox extracts), plus real worked examples derived from them.
- **Secrets & infrastructure specifics** — keys, tokens, decrypt passwords, account/zone/app/tunnel IDs, UUIDs, credential filenames and scopes (`.cred` inventories), account credentials, internal machine hostnames, LAN/tailnet/public IPs, private endpoints, tunnel/CDN configs, live-site/subdomain inventories, device inventories, and the dedicated agent mailbox address or decrypt key.
- **Personal rules & project specifics** — real contents of `projects/<name>/` (trips, finances, health/body data, community/family logistics, work decisions), personal spending caps, persona files tied to real tastes/people, and specific child-safety exceptions.
- **Captures & security telemetry** — screenshots, scanned documents, media indexes, KV-shelf contents, and nightly security-audit baselines, reports, or collected logs.
- **Unscrubbed sibling-repo links** — do not link a private or companion repo whose own README/docs contain real emails, domains, or hostnames.

When in doubt, it is soul. The home keeps more than it gives.

---

## Verification: prove no soul leaked

A clean template is one where the owner's life cannot be found in it. Before publishing — and as a periodic audit — verify that a fresh clone reveals nothing private. The bar is simple: **a stranger who clones the template can learn the shape of the house and nothing about who lives in it.**

```bash
# In a clean checkout, far from the master folder:
git clone <the_intern remote> /tmp/the_intern_check
cd /tmp/the_intern_check

# The owner's and family members' names must appear NOWHERE — files OR history.
git grep -riE "<owner-and-family-names>"      # working tree
git log -p | grep -iE "<owner-and-family-names>"  # full history

# Private domains, internal hostnames, private repo names, and group-chat IDs:
git grep -riE "<private-domains|machine-hostnames|private-repos>"
git grep -riE "iMessage;[+-];|;chat[0-9]+"    # chat GUIDs

# Phones, emails (allow ONLY obvious placeholders: *@example.com, +1XXXXXXXXXX):
git grep -riE "\+1[0-9]{10}|[0-9]{10}"
git grep -riE "[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}"

# Network addresses, UUIDs, credentials, and secret markers:
git grep -riE "\b(10\.|172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.|100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.)[0-9.]+"
git grep -riE "[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}"
git grep -riE "\.cred\b|BEGIN .*PRIVATE KEY|age1|password|secret|token"
```

**Pass condition:** every command above returns **nothing** (or only obvious placeholders like `owner@example.com`, `+1XXXXXXXXXX`, and generic prose words like "token" or "secret"). A single real hit is a failed audit — fix it, and because git remembers, scrub the history too (the soul must be gone from the *timeline*, not just the tip).

The shortest form of the check, and the one to remember:

> `git clone the_intern && grep -ri <owner-name>` → **nothing.**

If that returns a line, the soul has leaked, and the contract has been broken.

---

## The contract, in one breath

Back-port shape, never soul. The template is the blueprint and stays empty; the master is the home and stays private. Improvements to *how the house is built* flow back; everything about *who lives in it* stays put. And you know it held when a stranger can clone the plans, read every room, and still never learn a single name.
