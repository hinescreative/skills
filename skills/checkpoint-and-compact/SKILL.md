---
name: checkpoint-and-compact
description: Use when Wes asks a T3 seat, on any model, to "checkpoint and compact", "compact and wake", "compact yourself", or "make a new session to compact and give you a wake-up poke". The seat saves its checkpoint, writes its own wake-up note, and launches a cheap helper thread that compacts the seat's thread once idle, checks it happened, and delivers the note. On request only; automatic compaction is card #1439's.
---

# Checkpoint and compact

A thread can't compact itself mid-turn. The seat saves its state, writes the note its
post-compact self needs, hands both to a helper thread, and ends its turn. The steps are
the same on any model; only the compact line and its proof differ by harness (table
below). Proven on Claude seats: the Meta lead 2026-11-21 (718K → 26K tokens, per Meta's
design note `notes/auto-compact-checkpoint-wake-2026-11-21.md`) and the Quadron lead
2026-11-30 (868K → 20.1K tokens on T3's compaction marker; wake delivered and acted on).

## Who runs it

- The thread being compacted, as its owning seat, on whatever model it runs.
- A side chat does not save for the owner (the `checkpoint` skill's ownership rule): it
  drafts the wake note and tells Wes to ask the main thread.
- Never in a `thread:delegated-task:*` child. T3 threads only: outside T3 there is no
  cross-thread send.
- A harness the table below doesn't list: still checkpoint and write the wake note, then
  tell Wes there is no known compact command for it yet. Launch no helper.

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
- title `<Seat> · compact and wake-up`.
- clientRequestId `<seat>-compact-<checkpoint commit>`. Make it once and reuse that exact
  value on any retry. Before retrying, look for a helper already launched under that
  title (`t3_thread_search`) and let it finish instead.
- message: the helper brief below, filled in.

End the turn at once with a short note to Wes: checkpoint commit, helper link, what's
still his. The helper won't send the compact until this thread is idle.

## Helper brief

```
role: helper. Wes asked (<thread>, <time>): "<his words>". <Seat> saved its checkpoint
(<repo> <commit>, pushed). Your only job: compact one thread and deliver its wake note.
Touch no files, cards or other threads; start no helpers.
Target: threadId <id>, environmentId <env> ("<title>"), harness <harness>.
1. t3_thread_wait on the target. While its run is not finished, call it again (it can
   return timedOut early). If that run ends interrupted or cancelled, Wes may have
   stopped it: send nothing, settle, and say so.
2. t3_thread_send the compact line below, mode "queue". Keep its runId and wait on that
   run the same way, with the same stop rule.
3. t3_thread_read the target's activity, paging back with beforePosition until you reach
   that run's first item. Look for a completed item of type "compaction" with that runId.
   Outcome: failed (no compaction item, or the run failed); confirmed (the item is there,
   the proof line is met, and the harness status below says confirmed); otherwise
   unconfirmed.
4. Send exactly one message, mode "queue", and don't wait for its answer.
   Confirmed: the wake note, verbatim.
   Otherwise: "Compact <unconfirmed|failed>: <what you saw>. Tell Wes this first. Don't
   retry the compact." then a blank line, then the wake note.
   Never send the compact line a second time.
5. Settle yourself (t3_thread_organize). End with two lines: the outcome and how you
   could tell, and what you sent.
Compact line: <from the table>
Proof line: <from the table>
Harness status: <from the table: confirmed or unconfirmed>
Wake note (verbatim): <step 3>
```

The wake goes out even when the compact isn't confirmed: it only asks the seat to reread
its saved state and continue assigned work, which is safe either way, and a seat left
idle would hide the failure.

## By harness

| Seat's harness | Compact line | Proof line | Harness status |
|---|---|---|---|
| Claude (claudeAgent, claude_bridge) | `/compact`, optionally followed by `Keep: <role>, <task>, <pointers>, <holds>` | completed compaction item in that run | confirmed (proven 11-21, 11-30) |
| Codex | exactly `/compact`, nothing after it | completed compaction item in that run | unconfirmed until a cross-thread run is qualified |
| Grok | exactly `/compact` | native compaction count went up; T3's item alone can be made by its adapter, and the count lives in a session file on the seat's machine | unconfirmed until a cross-thread run is qualified |

When a Codex or Grok run is qualified, change its harness status here.

## After the wake

The seat follows the `checkpoint` skill's pickup: read, explain, reconcile, continue.
Asking Wes is not approval.

## Not this skill

Automatic detection, timers, cold-reader checks and hooks belong to card #1439 (Meta
lead). This skill installs nothing and changes no config.
