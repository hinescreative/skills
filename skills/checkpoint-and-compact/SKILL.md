---
name: checkpoint-and-compact
description: Use when Wes asks a T3 seat, on any model, to "checkpoint and compact", "compact and wake", "compact yourself", or "make a new session to compact and give you a wake-up poke". The seat saves its checkpoint, writes its own wake-up note, and launches a cheap helper thread that compacts the seat's thread once idle, confirms it happened, and delivers the note. On request only; automatic compaction is card #1439's.
---

# Checkpoint and compact

A thread can't compact itself mid-turn. The seat saves its state, writes the note its
post-compact self needs, hands both to a helper thread, and ends its turn. Works for any
model T3 runs; only the compact command and its proof differ by harness (table below).
Proven on Claude seats: the Meta lead 2026-11-21 (718K → 26K tokens) and the Quadron lead
2026-11-30 (868K → 20.1K tokens; wake delivered and acted on).

## Who runs it

- The thread being compacted, as its owning seat, on whatever model it runs.
- A side chat does not save for the owner (the `checkpoint` skill's ownership rule): it
  drafts the wake note and tells Wes to ask the main thread.
- Never in a `thread:delegated-task:*` child. T3 threads only: outside T3 there is no
  cross-thread send.

## 1. Checkpoint

Use `checkpoint` (or `handoff` if the folder has no workspace page yet): page, record and
HANDOFF.md current, committed, pushed, remote checked. Note the commit. No compact on an
unpushed save. Anything the summary must keep belongs here, since not every harness lets
the compact command carry instructions.

## 2. Find this thread

The threadId and environmentId of the thread being compacted. Confirm with
`t3_thread_read` that the title and latest run are yours; `T3CODE_THREAD_ID` alone can
name a side chat.

## 3. Write the wake note

At most 150 words. Point to the state, don't copy it. No secrets.

> Wake-up after compact. You are <role> (this thread). Before acting, read <named
> checkpoint line> and <page link> with its record, and check anything newer than
> <checkpoint time>: messages, cards, git. Say in a few lines what you understand. Then
> continue your own assigned work: <next step, and what it waits on>. Ask Wes only for
> what needs his word: <list>. Holds stay held: <list or none>.

## 4. Launch the helper, then end your turn

`t3_thread_launch`, a top-level thread. Not `delegate_task`: a child's result comes back
to this thread and collides with the compact and the wake.

- model: the `cheap-check` row of `bin/board routing` (instance/model, split at the
  slash). Never a top-tier model for this.
- title `<Seat> · compact and wake-up`; clientRequestId `<seat>-compact-<YYYY-MM-DD-HHMM>`,
  so a retry can't start a second helper.
- message: the helper brief below, filled in.

End the turn at once with a short note to Wes: checkpoint commit, helper link, what's
still his. The helper can't start until this thread is idle.

## Helper brief

```
role: helper. Wes asked (<thread>, <time>): "<his words>". <Seat> saved its checkpoint
(<repo> <commit>, pushed). Your only job: compact one thread and deliver its wake note.
Touch no files, cards or other threads; start no helpers.
Target: threadId <id>, environmentId <env> ("<title>"), harness <harness>.
1. t3_thread_wait on the target until status is completed. It can return timedOut
   early; call it again.
2. t3_thread_send the compact line below, mode "queue". Keep its runId and wait on that
   run the same way.
3. t3_thread_read the target (activity, limit 5) and check the proof: <proof line>.
4. Proof found: send the wake note verbatim, mode "queue"; don't wait for the answer.
   No proof: don't retry, don't send the wake. Send one line instead:
   "Compact didn't take (<what you saw>); nothing else was sent."
5. Settle yourself (t3_thread_organize). End with two lines: did the compact happen
   (how you could tell), and was the wake sent.
Compact line: <from the table>
Wake note (verbatim): <step 3>
```

## By harness

| Seat's harness | Compact line | Proof it happened | Status |
|---|---|---|---|
| Claude (claudeAgent, claude_bridge) | `/compact`, optionally followed by `Keep: <role>, <task>, <pointers>, <holds>` | an item of type "compaction" ("Context compacted") in that run | proven 11-21, 11-30 |
| Codex | exactly `/compact`, nothing after it | a compaction item in that run | untested across threads |
| Grok | exactly `/compact` | a compaction item in that run; the native compaction count rising is the stronger sign, but its file lives on the seat's machine | untested across threads |

A harness not listed: exactly `/compact`, and treat it as untested. On an untested
harness, a helper that can see only the compaction item reports the compact as
"unconfirmed" rather than proven. The first run on any untested harness gets reported to
Wes either way.

## After the wake

The seat follows the `checkpoint` skill's pickup: read, explain, reconcile, continue.
Asking Wes is not approval.

## Not this skill

Automatic detection, timers, cold-reader checks and hooks belong to card #1439 (Meta
lead). This skill installs nothing and changes no config.
