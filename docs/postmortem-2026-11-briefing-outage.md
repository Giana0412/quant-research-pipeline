# Postmortem: Morning research briefing missed on 3 of 4 days (KAN-19, follow-up KAN-33)

| | |
|---|---|
| Incident | KAN-19 (follow-up: KAN-33) |
| Window | 2026-11-24 to 2026-11-29 (HKT) |
| Status | KAN-19 resolved 2026-11-29 13:59 HKT by the watchdog. KAN-33 fix deployed 2026-11-29 14:46 HKT; check pending on the 2026-11-30 07:30 backup run |
| Severity | Internal tooling. No trading or financial loss. |
| Format | Blameless. Times are HKT (UTC+8), the Mac's local clock, unless marked otherwise. |

---

## Summary

1. The daily briefing chain runs on a laptop under macOS launchd. It delivered no briefing on 2026-11-24, 11-25 and 11-27. The cause on 11-24 and 11-25 was the machine being off or asleep while on battery with the lid closed. On 11-27 a missing `timeout` binary stopped the chain.
2. The watchdog did detect the 11-24 and 11-25 failures, but it sent its alerts to a chat nobody was reading. On 11-27 its alert never left the machine, because the network was not up yet after wake.
3. Fixes so far: the chain holds a sleep lock while it runs, the machine wakes on a schedule, the watchdog waits for the network and retries, a Jira incident opens and closes automatically, and the "already sent" marker is now written by code. One follow-up (KAN-33) is deployed and waiting for its first real-world check.

> **Correction to the original ticket.** KAN-19 was titled "briefing stopped for 3 days (11/24~)". It was filed at 04:45 on 11-26, before that day's 06:00 run, and its description said "11/26: no chain log". The 11-26 run then completed at 06:25 and delivered the briefing. The three missed days were **11-24, 11-25 and 11-27**, not 11-24 to 11-26.

---

## Impact

| Date (HKT) | Briefing to team channel | Dashboard briefing tab | Event alerts | Source |
|---|---|---|---|---|
| 11-23 (baseline) | Delivered, about 06:06 | Updated: conclusion, easy, agents | Delivered | `ops/logs/20261123.log` lines 36–63 |
| **11-24** | **Not delivered.** The chain never started. | Not updated | None | No `20261124.log` exists. `watchdog.log` line 53 |
| **11-25** | **Not delivered.** The conclusion step had no input. | Partial (agents tab only) | Delivered 13:59, about 8 hours late | `20261125.log` lines 40–41, 58 |
| 11-26 | Delivered, about 06:21 | Updated: all three tabs | Delivered | `20261126.log` lines 55, 65–67, 74 |
| **11-27** | **Not delivered.** Both runs stopped at startup. | Not updated | None | `20261127.log` lines 1–2 |
| 11-28 | Delivered, about 06:23 (the machine was on battery, but the sleep lock held) | Updated | Delivered | `20261128.log` lines 2–3, 61–63, 102 |
| 11-29 | Delivered **twice** (06:08 and 07:42) | Updated twice | Delivered | `20261129.log` lines 75, 155, 174. KAN-33 |

- **Briefings missed:** 3 of the 4 scheduled mornings from 11-24 to 11-27.
- **Duplicate:** one extra copy of the full briefing posted on 11-29.
- **Alerting:** of the 3 failure days, 2 alerts went to an unread channel and 1 was lost to a network error (11-27). The watchdog also raised one false alarm (11-28).
- **Incident record:** KAN-19 stayed open about 3 days 9 hours (opened 11-26 04:45, resolved 11-29 13:59). Automatic resolution failed on 11-26 and was blocked by the false alarm on 11-28.
- **Not affected:** no trades or positions depend on the briefing. Headline collection was turned off on 11-26 for unrelated reasons (KAN-28, PR #15), so no irrecoverable data was lost in this window.
- **Same failure mode earlier:** the same sleep problem had already cost the 11-21 briefing (market snapshot killed, conclusion had no input: `20261121.log` lines 26 and 36) and delayed the 11-22 briefing to 08:14 (`20261122.log` line 45). No ticket was opened for either day.

---

## Timeline (HKT)

| Time | Event | Source |
|---|---|---|
| 10-28 → 11-25 | The watchdog raised an alert on 21 of the 27 days it logged in this range. Most alerts were variations of "chain ran on battery / slow chain". All went to a Telegram personal chat. | `watchdog.log` (count of alert lines from 10-28 to 11-25) |
| 11-23 06:09:53 | Last normal run before the incident: chain finished in 9 minutes, briefing sent. | `20261123.log` line 105 |
| 11-23 07:30:04 | Backup run sees the "sent" marker and skips. | `20261123.log` line 114 |
| 11-23 19:33:27 | Last power-log event before a gap of about 13.5 hours. | macOS power log (`pmset -g log`) |
| 11-24 06:00, 07:30 | Scheduled chain times. No chain log is written for 11-24. | Absence of `20261124.log` |
| 11-24 09:00:51 | Power log: "powerd process is started", meaning the machine booted. | `pmset -g log` |
| 11-24 10:23:01 | Clamshell sleep, on battery (87%). The machine stays mostly asleep through the afternoon. | `pmset -g log` |
| 11-24 15:11:57 | Watchdog: "chain did not complete (day 1). Briefing not sent." Sent to the Telegram personal chat. | `watchdog.log` lines 53–54 |
| 11-25 06:02:37 | Chain starts on battery (42%). | `20261125.log` lines 1–2 |
| 11-25 ~06:03 | Market snapshot LLM call fails: "Your computer went to sleep mid-response." | `20261125.log` line 16 |
| 11-25 07:31:20 | Market snapshot killed after 5,300 s (limit 600 s). | `20261125.log` line 18 |
| 11-25 13:58:43 | Agent review finishes after 23,243 s. The chain flags "sleep suspected". | `20261125.log` line 29 |
| 11-25 13:59:01 | Daily conclusion: "no input (market data missing)". No briefing. | `20261125.log` line 40 |
| 11-25 14:02:20 | Chain ends after 479 minutes. | `20261125.log` line 77 |
| 11-25 14:10:05 | Watchdog alert: "479 min, sleep suspected, 2 steps failed, ran on battery". Sent to the Telegram personal chat. | `watchdog.log` lines 56–57 |
| 11-26 04:17 | PR #5 merged: briefing moves from the Telegram team group to Slack. | PR #5 (mergedAt 2026-11-25T20:17:56Z = 04:17 HKT) |
| 11-26 04:32–04:33 | PR #8 merged: watchdog, health-check and event alerts move to Slack with a distinct "→ alert" marker. PR #9 merged: health-check stops sending and only writes to the log. | PR #8, PR #9 |
| 11-26 04:45:44 | **KAN-19 opened by hand**, labelled `watchdog`. Description: "The watchdog warned every day, but to the Telegram personal chat, which wasn't being read." | Jira KAN-19 `created`, description |
| 11-26 04:49 | PR #11 merged: the watchdog opens, comments on and resolves Jira incidents. | PR #11 |
| 11-26 06:00:04 → 06:25:02 | Chain runs in 24 minutes. Briefing sent to Slack about 06:21. | `20261126.log` lines 1, 55, 65, 95 |
| 11-26 07:30:01 | Backup skips. The marker was in the log only because the LLM copied it into its summary. | `20261126.log` lines 55, 97 |
| 11-26 09:37 | PR #13 merged and deployed (merge commit `d04b4d4`): `pmset disablesleep` lock while the chain runs, plus a 05:55 scheduled wake. The operator set up the sudoers rule and `pmset repeat` by hand. | PR #13. KAN-19 comment 09:37:16 |
| 11-26 14:00:36 | Watchdog: "normal, chain completed". The Jira resolve call fails with "The read operation timed out", so KAN-19 stays open. | `watchdog.log` lines 58–59 |
| 11-26 → 11-27 (exact time unknown) | Homebrew `coreutils`, which provides `timeout`, is removed from the machine. | README pitfalls table. `20261127.log` |
| 11-27 06:00:06, 07:30:04 | Chain stops immediately: "timeout command missing — abort (brew install coreutils)". | `20261127.log` lines 1–2 |
| 11-27 15:51:34 | Watchdog detects the failure, but DNS resolution fails ("nodename nor servname provided"). The Slack alert and the Jira comment are both lost. | `watchdog.log` lines 60–103 |
| 11-28 03:28:27 | `coreutils` reinstalled, this time as an explicit (on-request) install. | Homebrew install metadata |
| 11-28 03:29 | PR #19 merged: watchdog waits up to 2 minutes for the network before sending, and Jira connection failures are retried. KAN-19 comment explains 11-26 and 11-27 (the comment says #14 and is corrected to #19 five seconds later). | PR #19. KAN-19 comments 03:29:33 and 03:29:38 |
| 11-28 03:38 | PR #20 merged: README pitfalls table now covers sleep, the missing `timeout`, network after wake, and the duplicate-send marker. | PR #20 |
| 11-28 06:00:04 | Chain starts. Sleep lock acquired. On battery (50%). | `20261128.log` lines 1–3 |
| 11-28 06:23:29 | Chain finishes in 23 minutes. First successful run under the new lock. | `20261128.log` line 102 |
| 11-28 ~14:00 | Watchdog false alarm: "chain ran on battery". Posted to Slack and as a comment on KAN-19, which stays open. | `watchdog.log` lines 104–106. KAN-19 comment 13:59:58 |
| 11-29 06:01:08 → 06:09:05 | Chain runs in 7 minutes under the lock. Briefing posted at 06:08. The LLM's closing summary says "sent to the channel" but not the exact marker string. | `20261129.log` lines 1–2, 51, 75, 100. KAN-33 |
| 11-29 07:35:31 → 07:43:04 | The backup run finds no marker and runs the whole chain again. A second copy of the briefing is posted at 07:42. | `20261129.log` lines 102, 155, 174, 197. KAN-33 |
| 11-29 13:59:56 | Watchdog: "normal". **KAN-19 resolved automatically.** | Jira KAN-19 comment and `resolutiondate` 13:59:57. `watchdog.log` lines 107–108 |
| 11-29 14:45:49 | KAN-33 opened: duplicate send plus the battery false alarm. | Jira KAN-33 `created` |
| 11-29 14:46 | PR #21 merged and deployed: `send_slack.sh` writes the "sent" marker to the chain log itself, and the battery warning only fires if the sleep lock also failed. | PR #21. KAN-33 comment 14:46:27 |

*Clock note:* Jira timestamps are about 10 s earlier than the Mac's own log lines for the same watchdog run (for example, the KAN-19 resolve comment is at 13:59:56, but the watchdog log line is at 14:00:06, and the job cannot start before 14:00:00 Mac time). This looks like clock skew between the Mac and the Jira server. It does not change the order of any events above.

---

## Detection

**How it was noticed.** On 11-26 at 04:45 the operator opened KAN-19 by hand, roughly 46 hours after the first missed briefing. The ticket gives the reason for the delay: *the watchdog warned every day, but to the Telegram personal chat, which wasn't being read.* The sources do not say what finally prompted the operator to look.

**Why the failure was effectively silent.** The system was not silent. It raised alarms that nobody saw or believed:

1. **Alerts went to an unwatched channel.** The watchdog correctly reported both 11-24 ("chain did not complete, briefing not sent") and 11-25 ("479 min, sleep suspected"). Both went to a Telegram personal chat that was not being read at the time.
2. **Alert fatigue.** From 10-28 to 11-25 the watchdog alerted on 21 of the 27 days it logged. Most of those alerts were "ran on battery" or "slow chain", and on most of those days the briefing still went out late or partly. A real outage looked the same as normal noise.
3. **The run on 11-25 looked like a success.** The chain reached its "end" line, the dashboard push succeeded, and an event alert went to the team channel at 13:59. Only the briefing was missing. The chain did mark the failed steps 🔴, so the signal was there, but only for someone reading the log.
4. **The in-chain health check shares the chain's fate.** `health-check.sh` is the last step of the chain. When the chain never starts (11-24, 11-27), the health check never runs either. This is why the separate 14:00 watchdog exists.
5. **The watchdog shares the host's fate.** The watchdog runs on the same laptop. On 11-24 it only ran at 15:11, after the machine woke. On 11-27 it detected the failure but could not send its alert because the network was not up yet.

---

## Root causes and contributing factors

### RC1: The host was off or asleep during the chain window (11-24, 11-25)

- **11-25: sleep during the chain.** The chain started on battery at 42%. The LLM call reported "Your computer went to sleep mid-response". The power log shows the machine in maintenance-sleep cycles about every 7 minutes from 05:56 onward. Two earlier mitigations could not help:
  - `caffeinate -i -s` does not prevent clamshell (lid-closed) sleep on battery. The `-s` flag only works on AC power. This is documented in the `ops/evening-chain.sh` header from an earlier incident on 10-25.
  - The per-step `timeout` limits freeze while the system sleeps, so a 600 s limit took 5,300 s of wall time before it fired (`20261125.log` line 18). The chain only detected sleep afterwards, using its own "took more than twice the limit" check.
- **11-24: no chain ran at all.** No log file exists for that day. The macOS power log has no entries between 11-23 19:33 and a `powerd` start (boot) at 11-24 09:00:51. This suggests the machine was powered off or restarted through both the 06:00 and 07:30 trigger times. launchd runs a missed calendar job when the machine *wakes* (comment in `ops/evening-chain.sh`). The evidence suggests it did not replay the missed job after this boot. *This is inferred from the absence of a log; no line confirms it.*
- **Contributing:** the machine was routinely on battery overnight. The chain logged "running on battery" on 11-21, 11-22, 11-25 and 11-28.

### RC2: Alerts were routed to a channel nobody watched, and were too frequent to trust

Covered under Detection. The watchdog was designed to turn silence into a positive signal (header of `ops/chain-watchdog.sh`). That only works if the signal reaches someone who acts on it.

### RC3: A required binary disappeared (11-27)

The chain uses `timeout` from Homebrew `coreutils`, which is not part of base macOS. According to the README pitfalls table, `coreutils` had only been installed as a dependency of another package and was removed during a Homebrew cleanup. The chain's guard worked as intended: it refused to run without step limits and logged a clear 🔴 line. The failure was the alert that should have followed (RC4). `coreutils` was reinstalled on 11-28 at 03:28 as an explicit install, so dependency cleanup will no longer remove it.

### RC4: The watchdog sends right after wake, before the network is ready (11-26, 11-27)

Under launchd, a 14:00 job on a sleeping laptop runs when the machine wakes. At that moment Wi-Fi or DNS is often not ready yet:
- 11-26 14:00: Jira returned "read operation timed out", so the automatic resolve was skipped.
- 11-27 15:51: DNS failed, so the Slack alert and the Jira comment were both lost. This was the only day of the incident when the watchdog itself failed to report.

### RC5 (follow-up KAN-33): The "already sent" marker came from LLM output, not code (11-29 duplicate)

The 07:30 backup run decides whether today's briefing went out by searching the chain log for the marker string `발송 성공 → 그룹` ("send succeeded → group"). The conclusion step runs an LLM (`claude -p`), and the LLM calls `send_slack.sh`. So the sender's success line went to the **LLM**, not to the chain log. The marker reached the log only when the LLM happened to copy it into its closing summary:
- 11-26 and 11-28: the LLM quoted the marker string, so the backup skipped correctly.
- 11-29: the LLM wrote "sent both to the channel" without the exact string, so the backup ran the full chain again and posted a second copy.

The deduplication therefore depended on how the LLM chose to word its summary.

### RC6 (follow-up KAN-33): The battery check did not account for the new sleep lock (11-28 false alarm)

After PR #13, a run on battery with the sleep lock held behaves normally (23 minutes on 11-28). The watchdog still alerted on any "running on battery" line, and that alert kept KAN-19 open an extra day.

### Latent defect found along the way

In the Telegram era, event alerts also printed the `→ 그룹` marker. On a day when the briefing failed but an event alert succeeded, the backup run would wrongly skip. PR #8 fixed this with a separate `→ 알림` ("→ alert") marker. There is no evidence that it caused a missed briefing in this window.

---

## Resolution

1. **Stop the sleep (PR #13, 11-26).** The chain takes a `pmset -a disablesleep 1` lock only while it runs and releases it in an EXIT/INT/TERM trap. A sudoers drop-in allows exactly the two `pmset` commands without a password. If the sudoers rule is missing, the chain logs a warning and runs as before. A scheduled wake at 05:55 (`pmset repeat wakeorpoweron`) wakes the machine before the 06:00 trigger. If the chain is killed so hard that the trap never runs, the watchdog releases a leftover lock at 14:00.
   - *Verified:* the 11-28 run on battery (50%) acquired the lock and finished in 23 minutes. The 11-29 runs also acquired the lock.
2. **Restore the dependency (11-28).** `coreutils` reinstalled as an explicit install. Documented in the README pitfalls table (PR #20).
3. **Make the watchdog robust to wake (PR #19, 11-28).** Before sending, it waits for the network for up to 2 minutes (12 checks, 10 s apart) and sends anyway if the network never comes up. `jira_incident.py` retries connection failures 3 times, 15 s apart. It does not retry a POST or PUT whose response timed out, because the write may already have succeeded and a retry would create a duplicate incident.
4. **Make incidents visible and stateful (PRs #5, #8, #11, 11-26).** Briefings and alerts now go to Slack. The watchdog opens one Jira incident per outage, comments on each further failed day, and resolves the incident on the first clean day. This happened automatically on 11-29 at 13:59.
5. **Write the marker from code (PR #21, 11-29).** When `send_slack.sh` runs inside the chain (`CHAIN_DATE` is set) and sends to the team channel, it appends its own marker line to the chain log. Test sends outside the chain, alerts and failed sends do not write the marker.
6. **Remove the false alarm (PR #21, 11-29).** "Ran on battery" only counts as a problem if the sleep lock also failed. A slow run is still caught by the existing check for runs over 180 minutes.

---

## What went well

- **The chain reported its own failures.** It did not trust exit codes. A step that exited 0 but produced no output file, or ran for more than twice its limit, was marked 🔴 with the reason ("sleep suspected", "no input"). Every root cause in this document could be read from the logs afterwards.
- **The missing-dependency guard was correct.** On 11-27 the chain refused to run without step limits and logged a fix-it hint (`brew install coreutils`). It did not hang indefinitely.
- **Downstream steps did not report upstream failures as their own.** On 11-25 the conclusion step said "no input", not a second 🔴, which kept the root cause readable.
- **The watchdog detected every failure day.** Its weak points were delivery and noise, not detection.
- **Fixes were small and reversible, and each was verified.** The sleep lock falls back gracefully without sudoers. The Jira code fails open, so the Slack alert still goes out if Jira is down. Each PR lists its checks (dry runs, `bash -n`, tests against an unreachable host).
- **The Jira lifecycle was exercised end to end.** The incident was opened, received an automatic comment on 11-28, and was resolved automatically on 11-29.

## What went poorly

- About 46 hours passed between the first missed briefing and anyone acting on it, even though alerts had been sent.
- The watchdog alerted on 21 of 27 days before the incident, so its alerts carried little weight.
- The first fix exposed the next failure. The 11-27 failure (missing `timeout`) and the lost 11-27 alert happened after PR #13, so the first full day under the fix still failed.
- The ticket's own description was wrong about 11-26 because it was written before that day's run. The ticket title still says "3 days from 11/24".
- One fix was over-inclusive. The battery alert was not updated when the sleep lock made it obsolete, which delayed resolution by a day.
- The deduplication design had a hidden dependency on LLM wording. It worked on 11-26 and 11-28 by luck.

---

## Action items

| # | Item | PR / commit | Status |
|---|---|---|---|
| 1 | Sleep lock (`disablesleep`) while the chain runs; trap release; watchdog releases a leftover lock | PR #13 (`bb99365`, merge `d04b4d4`) | Done. Lock verified in the 11-28 and 11-29 logs. Leftover-lock release not yet exercised. |
| 2 | 05:55 scheduled wake and sudoers drop-in (manual host configuration) | Operator, per PR #13 | Done (KAN-19 comment 11-26 09:37) |
| 3 | Reinstall `coreutils` as an explicit install | Manual, 11-28 03:28 | Done |
| 4 | Watchdog waits for the network before sending; Jira client retries connection failures but not timed-out writes | PR #19 (`c871f80`) | Done |
| 5 | Move briefing and alerts to the watched Slack channel; separate "→ alert" marker | PR #5 (`2059c54`), PR #8 (`4da6771`) | Done |
| 6 | Watchdog opens, comments on and resolves a Jira incident automatically | PR #11 (`ca7b40e`) | Done. Exercised 11-28 (comment) and 11-29 (resolve). |
| 7 | Document the pitfalls (sleep, missing `timeout`, network after wake, marker string) | PR #20 (`d4c68c2`) | Done |
| 8 | `send_slack.sh` writes the "sent" marker to the chain log from code | PR #21 (`a537e7e`) | Deployed. Check pending: the 11-30 07:30 backup should log "already sent today — skip" (KAN-33, in progress). |
| 9 | Battery warning only when the sleep lock also failed | PR #21 (`a537e7e`) | Done. Dry run: 11-28 → normal, 11-27 → still alerts. |
| 10 | Heartbeat for the watchdog itself. Since PR #9 the health check only writes to the log, so a dead watchdog would go unnoticed. | — | **Proposed** (from this review; not tracked) |
| 11 | Outside dead-man's switch: something off the laptop that alerts when no "chain done" ping arrives by a deadline | — | **Proposed** (not tracked) |
| 12 | Catch-up after boot: if the machine boots after the 07:30 trigger and today's chain hasn't run, start it (11-24 case) | — | **Proposed** (not tracked) |
| 13 | Preflight check for every external binary the chain needs (not only `timeout`), reported through the watchdog | — | **Proposed** (not tracked) |
| 14 | Fix stale "06:00 KST" comments in the launchd-related scripts. The job fires on the Mac's local clock, which is HKT. | — | **Proposed** (not tracked) |

---

## Lessons

1. **Success markers must be written by code, not by the LLM.** If a control decision (here, "skip the backup run") reads a string, the component that knows the outcome must write that string to the place the decision reads. LLM output is a report, not a record.
2. **A watchdog must not share fate with what it watches, including the host and the network.** Running as a separate job removed one shared dependency: the chain itself. But the watchdog still shared the laptop's power state and network. The next step is a check that lives off the laptop.
3. **Delivery is part of detection.** An alert that goes to an unread channel, or fails to send, is the same as no alert. Alert routing deserves the same testing as the check that produces it.
4. **Noisy alerts hide real ones.** If an alarm fires on most days, people learn to ignore it. Each warning should mean "act now". Conditions that are only informational belong in the log or a daily summary.
5. **Timeouts based on process timers do not survive sleep.** On macOS, `timeout`'s clock stops while the system sleeps. Measure elapsed wall time yourself and treat "more than twice the limit" as evidence of sleep.
6. **Pin your dependencies explicitly.** A tool that was only installed as a side effect of another package can disappear when that package is cleaned up. Install required tools explicitly, check for them at startup, and fail loudly if they are missing.
7. **Code that runs right after wake must wait for the network.** Anything scheduled on a laptop can run seconds after wake. Wait for connectivity, retry idempotent calls, and do not retry non-idempotent writes whose response timed out.
8. **"Finished" is not the same as "delivered".** On 11-25 the chain finished and four of its steps reported success, but the one output that mattered was missing. Check the output itself, not the exit code.
9. **Write the incident record after the facts, not before.** KAN-19's "3 days" included a day that later succeeded. Update the ticket as the timeline changes.

---

## Appendix: Architecture

```
                         macOS laptop (local clock HKT)
 ┌──────────────────────────────────────────────────────────────────────────┐
 │  pmset repeat wake 05:55 ──► (machine awake)                             │
 │                                                                          │
 │  launchd: evening-chain   06:00  (+07:30 backup)                         │
 │    └─ ops/evening-chain.sh                                               │
 │         caffeinate -i -s  →  require `timeout`  →  skip-file check       │
 │         → lock (mkdir + PID)  →  "already sent today?" grep marker       │
 │         → sudo -n pmset disablesleep 1   (released in EXIT trap)         │
 │         → battery check (log line)                                       │
 │         → steps, each under `timeout -k 60 <limit>`, wall-time measured, │
 │           output file checked:                                           │
 │             1 archive-newsletters   (900 s)                              │
 │             2 market-snapshot       (600 s)  ── LLM                      │
 │             3 agent-review          (2000 s) ── LLM                      │
 │             4 daily-conclusion      (480 s)  ── LLM ─► send_slack.sh ──┐ │
 │             5 dashboard-push        (60 s)   ─► sheet ─► dashboard     │ │
 │             6 event-alerts          (90 s)   ─► send_slack.sh --alert ─┤ │
 │             7 health-check          (120 s)  log only (since PR #9)    │ │
 │         → "end (N min)" line in ops/logs/YYYYMMDD.log                  │ │
 │                    ▲                                                   │ │
 │                    │ since PR #21: send_slack.sh appends               │ │
 │                    │ "[발송] ... → 그룹" marker itself                 │ │
 │                    └───────────────────────────────────────────────────┘ │
 │                                                                          │
 │  launchd: chain-watchdog  14:00 (runs on wake if asleep)                 │
 │    └─ ops/chain-watchdog.sh                                              │
 │         reads chain log: "end" line? duration > 180 min? 🔴 lines?       │
 │         battery and no lock?  N days in a row?                           │
 │         releases a leftover disablesleep lock                            │
 │         wait_net (≤ 2 min)  ──►  Slack alert                             │
 │                             ──►  jira_incident.py open | resolve         │
 └──────────────────────────────────────────────────────────────────────────┘
                 │                                   │
                 ▼                                   ▼
        Slack briefing channel               Jira (incident per outage,
        (team readers)                       comment per day, auto-resolve)
```

Failure points in this incident: **[A]** host off or asleep (11-24, 11-25). **[B]** `timeout` missing, so the chain stopped at its guard (11-27). **[C]** watchdog ran before the network was up, so Slack and Jira calls failed (11-26, 11-27). **[D]** the marker existed only in LLM output, so the backup re-sent (11-29). **[E]** alerts went to an unread channel and fired too often (through 11-25).
