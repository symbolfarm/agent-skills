---
name: charter-cycle
description: Execute authorized charter requirements from a fresh queue, preserve research context across tasks, and close with evidence and a useful handover. Use for scheduled charter work or when asked to work a charter.
license: MIT
metadata:
  version: "7"
---

# Charter cycle

The user chooses direction, authorizes charters and assigns eligible workers.
Agents may draft themes and requirements in an authorized planning conversation,
but themes are non-executable and a draft grants no authority. Do not derive or
activate a charter merely because a theme has headroom or the queue is empty.
Explicit user steering updates the applicable instruction; record it without
demanding a second approval ritual. Do not weaken a success condition to declare
success.

## Orient and select

Read the portfolio's `WORKFLOW.md`, `QUEUE.json`, the selected charter, and the
relevant research overview. Historical queues are reference material only.
Read repository instructions before editing. Where a project registry exists,
verify active state and permission for the intended edits/commits; a charter does
not silently reopen an archived or human-only repository. The portfolio queue
orders charters; requirements follow their declared order and dependencies.
Explicit worker eligibility and profile capabilities determine
whether work can run, not its strategic rank. Never fall back to old tasks.

Use `../../scripts/charter_queue.py` relative to this skill. Scheduled workers
are defined by the portfolio's `WORKERS.json`; their profile supplies a stable
identity prefix, verified capabilities, wind-down budget, health source and
structured-report sink. Charters name their `eligible_workers` when the user
authorizes them. Themes provide direction but are never executable work and do
not route a charter automatically. Read
`references/worker-profiles-and-closeouts.md` when setting up or changing a
worker profile, or when claiming as an interactive worker.

```
python3 <script> --queue <portfolio>/QUEUE.json next --worker <worker-id>
python3 <script> --queue <portfolio>/QUEUE.json claim --worker <worker-id> --holder <unique-run-id>
```

The holder must begin with the profile's current `holder_prefix` followed by `-`.
An optional `legacy_holder_prefixes` list preserves validation of immutable
historical transitions after a worker rename, but those prefixes cannot be used
for new claims or reports. Every worker must also have an independent health
source; duplicate cron job ids or canonically identical health-file paths are a
configuration error. The helper derives capabilities from the profile;
callers must not claim capabilities ad hoc. A null selection is a successful
no-op. Missing/malformed configuration,
an unknown worker or an active requirement no eligible worker can run is an error,
not an empty queue. `next` is advisory; `claim` selects again under an atomic queue
lock and acquires repository locks before recording ownership. Workers run
concurrently, one claim each: another worker's claim blocks only the repositories
it locked. A Git commit alone is not a lock in a shared worktree.

The helper commits every queue change itself (claim, task, finish, recover),
limited to `QUEUE.json`. In the portfolio, commit only the paths you changed, by
name; never `git add -A` or `git add .` there, which would sweep another worker's
in-progress changes into your commit.

The queue contains lifecycle/routing data; the charter owns requirement wording.
An entry is executable only with `status: active` and `authorized_by` recording
actual user authorization. Only the user can activate a draft or lift a deferral.
Never claim with a reused run id.

## Interpret, then work

Briefly state the research question/outcome as understood, what would constitute
a useful answer, consequential assumptions, and the first step. Proceed under
existing authority; ask only when the unresolved interpretation would materially
change the work or cross a boundary. Record an unresolved question beside the
requirement in its progress or blocked reason so it survives the session.

Decompose as learning requires. A task is roughly one context and is useful when
work needs a handoff/restart; no task is necessary for work completed directly.
Do not manufacture a complete future task tree before investigating.

For a durable task, the helper creates a brief carrying the parent requirement
and records its path on the claimed requirement:

```
python3 <script> --queue <queue> task --token <claim-token> --repo <repo-path> --id EXP-1 --title 'Compare the baseline'
```

Fill its research context, intended check and continuation notes before handoff.
Tasks live in `.tasks/current/`; old `.tasks/LOG.jsonl` is not a selection source.
Revise or split tasks within the charter. Keep the requirement's outcome fixed
unless the user changes it. Repository lists locate authorized work; incidental
caller/test/doc edits inside them do not need another approval.

A question charter (`assets/question-charter-template.md`) authorizes a question
and a budget in place of a requirement list. Its one requirement is the question.
The worker owns the sequence of experiments and derivations inside the budget and
boundaries, and re-plans from the notebook after each result rather than
following a plan written beforehand. Each run releases the requirement `ready`
with what changed in belief, what was spent and the next step. Finish `done` when
the question is answered to the charter's stated standard; a credible negative
answer counts. When the budget is spent first, finish `blocked` with what is
known and what remains open, because extending the budget is the user's decision.

For research, name the notebook claim or open question the work is meant to
move. Before a run or a derivation, record what you expect and which result would
change the plan. That prediction is a calibration record, not a bar to clear.
Record setup before running, preserve observations and negative results,
investigate credible alternatives within the budget, and update current
understanding with evidence, uncertainty and provenance. Hold each claim to the
standard for its kind of evidence: a number traces to a commit, config and seeds,
with a baseline from the same harness and the spread across seeds known before a
difference is read as an effect; a derivation lists its assumptions and the
limits where it stops holding; a source claim rests on the primary source.
`research-notebook` gives the full standard. Close by saying how the belief
changed, including when it did not.

Before a result changes a claim that later work will build on, have an agent that
did not produce it try to break it: a fresh-context subagent, or another vendor's
agent where the worker has one. It reruns the key number, looks for the confound
or the bug, and attacks the weakest assumption. Record what it tried and what
happened. A break that succeeds is a finding. A claim nobody else has challenged
is recorded as `provisional`. An agent's qualified
assessment need not wait for human ratification. Never present it as the user's
endorsement or independently corroborate a claim by repeating another report.

## Long-running jobs in a scheduled run

A scheduled run is non-interactive: the session ends when the agent ends its
turn. Nothing wakes it for a background-task notification or a monitor event,
and anything started with a shell `&` or a background tool call dies with the
session. Never end a turn waiting on such a job, and never say you will "report
back" — there is no later.

A job that fits the session runs in the foreground, or in the background with
repeated bounded foreground waits, each under the tool timeout:

```
timeout 540 bash -c 'until grep -qE "^DONE|Traceback" run.log; do sleep 15; done'; tail -5 run.log
```

A job longer than the session is started detached, from a claimed requirement,
when the worker profile has `max_job_hours` and the charter's queue entry has a
`gpu_hours` budget:

```
python3 <script> --queue <queue> job-start --token <claim-token> --hours 6 \
  --log results/run.log [--cwd <claimed-repo>] -- <command...>
```

`--hours` is reserved against the charter's remaining budget and is the job's
deadline: the job is stopped when it passes. A finished job is charged what it
used; a lost one up to its last heartbeat. The job keeps running after your
session ends, and your claim and repository locks stay held for it. Before ending
the session, commit what exists, write a task brief (`task`) saying what is
running, what output to expect and how to analyse it, then `check-exit` and close
out `advanced` with that continuation — the held claim is accepted because it
has your job. The worker's next run claims as usual and is handed this
requirement back once the job has finished (`resumed_from` in the result), with
the job's status, exit code and hours in the requirement's `jobs` record. Job
output written into the repository must be committed or ignored before `finish`.
`jobs` lists every job's live status. If the budget is spent, stop and report it;
never split a job to fit under the ceiling.

Where the container sets `CHARTER_RESOURCE_LOCKS`, a job holds an exclusive
lock on its compute resource (`--resource`, default `gpu0`) for its whole life,
shared with every other worker on the host. If another job holds it, `job-start`
refuses at once and names the holder and its expected end; add
`--wait-minutes <n>` to wait first. While the GPU is busy, scheduled selection
skips requirements that declare `requires: ["gpu"]` and hands you other
eligible work, so declare `gpu` only where the card is used. A refusal (the
card was taken after your claim) reserves nothing: do work that
needs no GPU, or close out `advanced` saying the GPU was busy until when. GPU
work inside the session, such as a timed probe, takes the same lock:

```
python3 <script> --queue <queue> resource-run --minutes 20 [--wait-minutes <n>] -- <command...>
```

Its output and exit status are the command's own.

## Close or leave a continuation

Verify the requirement itself. Completing tasks or passing unrelated tests is
insufficient. Record a direct evidence reference and explain what it establishes.
Superseded documentation is deleted, or moved under an `archive/` path — never
left in place with a note on top. The path is what a later reader or a grep
result shows; a banner is invisible until the file is already open, and an agent
without memory of the decision will follow what it finds. No live document links
to an archived one, because links are how stale text keeps circulating. Do this
at close-out, for the documents the work touched, rather than as a separate
sweep. Dated records, digests and notebook notes are evidence rather than
instructions: those stay where they are and take a visible correction instead.

Use `digest` when the result materially changes what its reader understands or
can do, at a meaningful finding or charter closure; no automatic per-task digest.
A digest may recommend a next step while distinguishing evidence from advice.

If the work suggests something worth trying outside this requirement, record it
as one new file in the portfolio's `ideas/` directory, in the shape its README
gives, and commit only that file. An idea authorizes nothing: do not pursue it,
and do not let it widen the requirement you are working.

Commit work before the queue transition. The helper releases only locks bearing
this claim's token:

```
python3 <script> --queue <queue> finish --token <claim-token> --state done --evidence 'repo commit/path: what this establishes'
python3 <script> --queue <queue> finish --token <claim-token> --state ready --note 'repo commit .tasks/current/<task>.md: next action in one clause'
python3 <script> --queue <queue> finish --token <claim-token> --state blocked --note 'Decision needed and where it is written up'
python3 <script> --queue <queue> check-exit --holder <unique-run-id>
```

Queue notes and evidence are pointers, at most 300 characters each and three
evidence items; the helper refuses longer text. Write the result, the exact
continuation and the decision needed in the work repository first, then point
to it.

After `check-exit` passes, every scheduled run writes one bounded close-out through
the helper, including a healthy no-op. The report is transport rather than primary
evidence: point to commits, checks, digests or notebook entries instead of copying
them. Use `completed` only with evidence, `advanced` only with an exact continuation,
and a unique holder so retries cannot duplicate an entry:

```
python3 <script> --queue <queue> report --worker <worker-id> \
  --holder <unique-run-id> --state completed --item <charter/requirement> \
  --summary 'What changed and why it matters' --evidence 'commit/path: check'
```

For a no-op omit `--item` and use `--state no-op`. A reporting failure does not
rewrite a verified queue transition, but it must be named in the final response.
The configured wind-down reserve exists to leave enough time for commit, `finish`,
`check-exit` and this report; do not begin new work inside it.

Use `ready` for resumable work and `blocked` only when no further authorized
progress on that requirement is possible. Before blocking, trace each
constraint you cite to its source: the charter, `WORKFLOW.md`, local policy, or a
dated probe. A rule you or an earlier task added in code or docs is a design
choice, not a block; if relaxing it would stay within the charter, relax it, or
say plainly in the note that the block is self-imposed and what the charter
actually requires. Verify your work repositories are
clean. A task brief's completion note records its result; the queue's
evidence independently establishes requirement completion. Charter completion
is derived from all requirements being done or explicitly dropped by the user.

Budget scheduled runs by execution time or context-sized work, not by completed
requirements of arbitrary size. Finishing or blocking a requirement does not end the
run: if time outside the wind-down reserve and enough context remain, run `next`
and claim again, one claim at a time. Give each claim its own holder (append
`-2`, `-3` to the run's holder) and write one close-out per claim, since the
helper keys reports by holder. Stop when the budget, context or queue runs out. Preserve continuation before context/time runs
out. Release `ready` only with the work committed: uncommitted residue makes the
requirement unselectable on the next run, including by you resuming it. Your own
open claim blocks you from claiming anything else, and `next` reports another
worker's expired claim as stalled; both come with the command that clears them. A stale claim requires inspection; `recover --item <id>
--reason ...` (or `--token`) releases it only after confirming the previous worker
is no longer running and preserving its work. An expired claim is never seized
automatically. Never clear another worker's dirty files to make work eligible.
