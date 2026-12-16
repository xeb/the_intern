# Heartbeat — The Absence Detector

*Everything in a household that runs on a schedule fails the same way: **silently**.*

A cron job stops firing, a log stops growing, and the only signal is that something **didn't**
happen. A dropped iteration leaves no artifact inside the loop, so something *outside* the loop has
to notice its absence. That is the job of `tools/heartbeat/` (with live state stored in
`state/heartbeat/`).

---

## The pieces

| File | Purpose |
| --- | --- |
| `jobs.toml` | Inventory of every watched job: cadence, staleness limit (`max_age`), `critical` flag, and declared `blind_spot`. **A job not listed here is not watched.** (Schema: [../examples/jobs.example.toml](../examples/jobs.example.toml).) |
| `hb` *(wrapper)* | Wraps a cron command and stamps `state/heartbeat/<job>.json` with timestamp, duration, and exit code. |
| `sweep` *(detector)* | Reads `jobs.toml`, inspects every heartbeat (and live process pattern for `kind = "daemon"`), and reports anything quiet, failing, or blind. Supports `--quiet`, `--json`, `--notify`, `--init`, and `--ack <job>`. |
| `test_sweep` | Red-first fixture suite: hands the detector a known defect of every kind and asserts it fires. |

---

## Wrapping a cron job

```cron
*/5 * * * * cd /path && flock -n /tmp/example.lock /path/to/tools/heartbeat/hb <job-name> -- <command> >> job.log 2>&1
```

**Put `flock` outside the wrapper, never inside.** A run skipped for lock contention then writes no
heartbeat at all — which is correct, because a skipped run is not a run. If the lock holder hangs
forever, heartbeats go stale and the detector fires.

Long-lived processes not managed by a separate supervisor can use `kind = "daemon"` and a `pattern`
so the sweep checks liveness instead of run completion.

---

## Verdicts

| Verdict | Meaning |
| --- | --- |
| `OK` | Heard from inside `max_age`; last run exited `0`. |
| `STALE` | Ran fine before, then went quiet past `max_age` — the classic silent death. |
| `FAILING` | Still firing, exiting non-zero (optionally gated by `min_failures`). |
| `NEVER` | Registered in `jobs.toml` and has never once run. |
| `DOWN` | A daemon entry whose process is gone. |
| `BLIND` | Missing or unreadable heartbeat file/store — **not** a pass. |
| `UNSCOPED` | Missing or empty `blind_spot` in `jobs.toml`. |

---

## The four rules

1. **No data is never green.** If the heartbeat store cannot be read (for example, a wrong working
   directory), exit `BLIND` — loud and distinct — instead of reporting a clean run.
2. **An absent value is not a good value.** When registering a job (`sweep --init`), write an
   explicit "nothing recorded yet" envelope so *ran perfectly* and *never ran* are not
   byte-identical on disk.
3. **A miss is never aged out.** Flags land in `state/heartbeat/_misses.json` and stay until
   explicitly cleared with `--ack <job>`, even after the job recovers. A Friday miss must still be
   visible on Sunday; a watcher whose memory is one cycle deep only works while you are already
   watching.
4. **No green without a declared scope.** Every job declares in `jobs.toml` what watching it does
   *not* tell you. A missing `blind_spot` fails the sweep. An `OK` with no stated limits is an
   unbounded claim.

---

## Keep all state bounded

Nothing in `state/heartbeat/` should grow without a lid:

- Each `<job>.json` keeps a fixed ring buffer (e.g., last 20 runs) — a per-minute job's file is the
  same size in year three as on day one.
- `_misses.json` caps open entries (e.g., 200); overflow spills to `_misses.archive.jsonl`.
- `_misses.archive.jsonl` and `sweep.log` rotate at modest size caps, keeping one prior generation.
- Heartbeats for jobs removed from `jobs.toml` are archived with their final state, then pruned.

---

## Detector vs. repair (daily workflow)

- **Every 10 minutes (cron):** run `sweep --quiet --notify`. Stay silent when everything is clean;
  alert the owner only for jobs marked `critical`, rate-limited (e.g., at most once per job per
  day). The cron stays a **detector**, never a general-purpose repair agent.
- **First daily reply (agent session):** run `sweep --quiet`. When it reports issues, inspect logs
  and recent outbound messages, apply safe authorized repairs, verify the fix, and clear recovered
  misses with `sweep --ack <job>`. Leave unresolved failures visible and report exact human
  dependencies. **Never** replay time-sensitive household actions out of schedule, and **never**
  stamp a production heartbeat green from a dry-run or preview.

---

## System-wide blind spots

Even with per-job `blind_spot` entries, two limits apply everywhere:

- **Completion is not correctness.** Every verdict answers *"did it run?"*, never *"did it do the
  right thing?"* A job that runs on time and writes an empty file or sends the wrong text is `OK`
  to an absence detector.
- **Know what is outside the inventory.** `systemd` user units and anything started by hand are
  watched by their own supervisors or a separate service checklist — not by cron heartbeats alone.
