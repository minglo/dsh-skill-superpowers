# DeepSeek Harness (dsh) Tool Mapping

Skills speak in actions ("dispatch a subagent", "create a todo", "read a file").
On the DeepSeek Harness these resolve to the tools below. The same mapping is
inlined into the bootstrap the plugin injects each session — this file is the
source for both.

| Action skills request | dsh equivalent |
| --- | --- |
| Invoke a skill | The `skill` tool, with the exact kebab-case name (`brainstorming`, `test-driven-development`) |
| Create a todo / mark complete (`TodoWrite`) | `todo_write` maintains the calling agent Session's own checklist; see [Todo lists](#todo-lists). It is not the Agent Teams shared board; shared tasks use `team_task_*`. |
| Read a file | `read` |
| Create a file | `write` |
| Edit a file | `edit` |
| Run a shell command (`Bash`) | `bash` on Unix, `pwsh` on Windows; `run_in_background: true` for long commands, then `job_output` / `job_kill` |
| Search file contents (`Grep`) | `grep` |
| Find files by name (`Glob`) | `glob` |
| Fetch a URL (`WebFetch`) / search the web | `web_search`, then `web_fetch` for one specific page |
| Dispatch a subagent (`Task`, `Subagent`) | Use `subagent` for a fresh, isolated child or `subagent_fork` when the child must inherit this conversation. Use `workflow` for large planned fan-outs. When the root Session enables Agent Teams, coordinate that same subagent tree through `team_task_*`; Team does not provide another creation path. |
| Ask your human partner a question | `ask_user_question` |
| Present a plan for approval | dsh plan mode — `exit_plan_mode` hands the plan to your human partner |
| Track a long-running objective | `create_goal`, `get_goal`, `update_goal`; for creation, lifecycle transitions, and human authority, see [Goal lifecycle and human authority](#goal-lifecycle-and-human-authority). |

## Skills

dsh has a native skill system: this plugin registers Superpowers' `skills/`
directory into the skill registry, so the skill catalog the session receives
lists every Superpowers skill and the `skill` tool loads one by name.
Names carry no `superpowers:` prefix on dsh — `superpowers:brainstorming` in
older prose is simply `brainstorming` here.

Loading a skill's `SKILL.md` with `read` is **not** the mechanism on dsh. Use the
`skill` tool; it returns the same body plus the base directory that the skill's
relative resources (`scripts/…`, `references/…`, `*-prompt.md`) resolve against.

The `using-superpowers` skill is injected as the session's bootstrap and is
already active — do not spend a `skill` call re-loading it.

## Subagents and Agent Teams

A root Session owns one **subagent tree**. That tree owns creation, identity,
discovery, messaging, inbox waiting, and lifecycle. **Agent Teams adds a durable
shared task board and coordination guidance to that same tree; it does not add
another member identity or control system.** Enabling or disabling Team does not
change how children are created, named, discovered, or contacted.

Read the actual tool list rather than inferring capabilities from a preset name
or the Team UI. Deployments and child presets can expose different tools.

| Visible capability | What it means and how to route |
| --- | --- |
| `subagent` or `subagent_fork` | Direct delegation is available. Choose by the child's required context, not by Team state. |
| `team_task_create`, `team_task_list`, `team_task_get`, and `team_task_update` | The caller's root Session currently has Team mode enabled. Use the shared board in addition to the ordinary subagent controls. |
| `interrupt_agent` | This composition permits ancestor-initiated interruption. Do not assume it exists when it is absent. |
| Neither direct creation tool is visible | Carry out the work directly, or use an independently visible execution surface such as `workflow` or `ralph` only when its own usage conditions are met. Do not invent delegation or control tools. |

The ordinary controls and the four Team task tools are independent capabilities.
The Team switch never changes the schemas of the ordinary controls.

### 1. Subagent tree

The baseline chain is:

**start a managed child → continue useful work → receive its completion notice.**

Local continuable children also support tree discovery, follow-up messages, and
inbox waiting. These controls remain ordinary subagent controls whether Team is
on or off.

| Tool | Capability |
| --- | --- |
| `subagent` | Starts a fresh child through its configured provider. Supply a complete, self-contained prompt and a short description. An optional `cwd` selects its initial working directory; later directory changes in either agent are independent. |
| `subagent_fork` | Starts a child seeded with all completed turns of the current conversation, excluding the current in-flight turn. Use it when new work should build on this context rather than when a skill requires an isolated fresh worker. |
| `list_agents` | Lists the root `lead`, the caller, and every reachable continuable descendant in the same tree. Rows contain `name`, `status`, and an optional description; there is no `scope` argument. |
| `send_message` | Sends to another agent in the same tree with `send_message({ agent, message })`. `agent` accepts a returned name such as `reviewer/checker` or a Session id. |
| `wait_agent` | Waits for input at the exact caller's next-step inbox. It reports only whether input arrived, never which agent settled. This is an ordinary subagent control and does not depend on Team mode. |
| `interrupt_agent` | Conditional on the composition. Uses `agent` and interrupts only a descendant of the caller. Built-in base and Web standard/cordis/ptc configurations set `interrupt: false`, so the tool is absent unless explicitly enabled. |
| `list_subagent_models` | Conditional on model discovery being enabled. Discovers authorized child provider/model routes and reasoning efforts; the same policy can expose `provider`, `model`, and `reasoning_effort` on delegation calls. |

#### Creation, context, and names

`subagent` and `subagent_fork` start independently managed activations and
immediately return `started subagent <name>`. This acknowledgement is not the
child's result. The runtime owns execution, outcome reporting, and cleanup. If
you are still online when the child finishes, it automatically delivers a
completion notice. The notice includes the final answer unless the child sent
you a message just before finishing; in that case, use the child's closing
message as the result and `send_message` if more work is needed. A parent that
is offline when the child finishes does not receive that automatic delivery, so
do not assume a completion notice was queued. After reconnecting, use the
child's available Session history to recover its recorded result, or ask a
continuable child for the result with `send_message`; a one-shot external
execution cannot be resumed for a new answer.

The root agent is named `lead`. Each child name is unique among its creator's
children. A nested descendant has a root-relative path such as
`reviewer/checker`; omitted names use the first free `agent-N`. Names are the
normal way to address messages, interruption, and Team task owners, while
Session ids remain accepted for historical or unnamed entries.

Start independent delegations together in one assistant message and continue
useful work while they run. A busy parent receives completion at its next step;
an idle parent is woken by it. A controller waits only by ending its turn: any
in-turn block on a child is the same mistake, whether it is `sleep`, `wait_agent`,
`job_output` with `wait: true`, or re-checking `list_agents`. Ending the turn is
not a progress report, not a stop, and not going offline; the settlement notice
starts the next turn. Ending the turn costs nothing; the child's result arrives on its own.
The one exception is a Team role below the root, which keeps its turn open with
`wait_agent` because ending the turn would release it; see
[Inbox waiting and completion](#inbox-waiting-and-completion).

#### Discovery and messaging

`list_agents` reports `running` or `inactive` from live turn activity. `inactive`
means no turn is executing, not completion, success, failure, or a released task
owner. One-shot and external entries do not appear as continuable rows. External
entries are traversal leaves; unreadable branches can report `corrupt`,
`unsupported`, or `unavailable` while the row itself remains a member.

A working message recipient receives input at its nearest step boundary. An
inactive recipient starts or cold-resumes a turn; only that recipient resumes,
not its creation ancestors. A successful send returns inbox acceptance and a
`messageId`, never the recipient's answer. Self-messages, unrelated trees,
unsupported recipients, and rejected admission fail explicitly.

Use `send_message` to steer an active local child or continue it after it
settles. External backends such as Codex, Claude Code, ACP, and DSH SDK
executions are one-shot from the caller's control perspective: they do not
accept follow-up messages, and any completion delivery follows the same
open-session and closing-message rules.

#### Inbox waiting and completion

`wait_agent` answers one question — is there new input for me right now? — and
its result is only `timedOut`. It never says which agent settled, or that one
did, so it is not a way to wait for a subagent. A controller that dispatches a
child and then calls it is waiting for an answer the tool does not carry.

It is the right tool for the case it names: you sent a message, the next step
cannot proceed without the reply, and there is no turn to end. A dispatched
child is not that case — pending input reaches a busy agent at its next step and
wakes an idle one, so waiting adds only the block.

**Team role exception.** A teammate below the root is a local subagent
activation, and an activation settles and releases its Agent as soon as it is
idle with no pending inbox input. The completion notice is delivered only to a
resident direct parent; an offline parent is not resumed and the notice is
dropped. A teammate that dispatches a child and ends its turn is therefore
released before the child finishes, and it never sees the result. A teammate
that must receive a child's result keeps its own turn open with `wait_agent`
until the notice arrives, then continues. Call it in a loop: each wait covers at
most one hour, and a timeout means no input yet, not completion. The root Lead
is unaffected — it stays resident and receives the notice after ending its turn.
This exception is about Team roles staying alive, not about ordinary root
delegation, whose lifecycle is unchanged.

#### Result delivery and turn completion

The `subagent` and `subagent_fork` creation receipts confirm startup, not the
work result. After dispatching, continue independent work or dispatch other
ready children. When only child results remain, end the turn. The completion
notice is delivered to the parent and wakes an idle but open parent Session;
ending the turn does not cut off result delivery. Ending a turn does not close
the Session; only a closed Session or a torn-down tree loses the notice.

This end-the-turn rule applies to the root Lead. A Team role below the root
cannot use it: ending its turn releases the role before its child finishes, and
the completion notice is dropped. That role keeps its turn open with
`wait_agent` instead; see [Inbox waiting and completion](#inbox-waiting-and-completion).

A completion notice carries the child's stop reason: `completed`, `error`,
`max-tokens`, `refusal`, or `aborted`. Only `completed` means the child turn
finished normally; handle every other reason as unfinished or failed. The notice
normally contains the final answer. If a local child sent its parent a message
just before finishing, the notice omits the closing text and that message is the
result.

If creation never produced a child — capacity, depth cap, an unresolvable route,
a denied provider, or a backend startup failure — the creation call reports the
failure directly and produces no separate completion notice to wait for.

When the parent Session has been disposed or its process has exited, the runtime
cannot deliver an automatic notice and does not queue one for later. After
reconnecting, recover the recorded result from the child's available Session
history, or ask a continuable child to summarize it through `send_message`. A
one-shot external execution cannot be resumed to generate a new answer.

A teardown failure after a normal finish is reported on the `subagent/end` event;
it does not rewrite the child's own stop reason in the completion notice.

#### Interruption and backend lifecycle

When `interrupt_agent` is visible, it accepts `agent` and requests interruption
of a direct child or deeper descendant. It is not available for a sibling,
oneself, or an unrelated tree. Acceptance means the stop request was accepted,
not that the target is already quiet.

For a local child, interruption stops only the current turn, preserves queued
input and descendants, and leaves the child available for follow-up. An external
execution stops permanently and cannot receive follow-ups. Descendants that the
interrupted agent started keep running.

#### Capacity and delegation depth

`maxActiveSubagents` limits simultaneous live or materializing activations in a
subagent tree, defaulting to eight. The root consumes no slot. Creation and cold
resume reserve capacity before yielding; disposal returns a slot only after
cleanup. Pending inbox work and stopping activations remain counted, while
sending to an already resident child reuses its slot.

This is a process-local **active-capacity** limit, not a cumulative Session
history limit. Completed work does not permanently consume capacity. At
capacity, creation or cold resume is rejected: wait for an existing child to
finish or continue using an existing agent.

Delegation depth is a separate policy. A depth cap remains enforced even when a
creation tool is visible, and child presets can remove creation tools entirely.
At the cap, do the work directly instead of attempting another delegation.
Optional child presets and model-route fields are available only when exposed by
the deployment; otherwise use configured or inherited values.

#### Skill-driven delegation and fix rounds

Superpowers' `subagent-driven-development`, `dispatching-parallel-agents`, and
`requesting-code-review` skills use `subagent` or `subagent_fork` according to
their context requirements. Team mode does not change those requirements.

For `subagent-driven-development` in either Team state:

- Dispatch a fresh ordinary `subagent` implementer per task.
- Dispatch a fresh ordinary `subagent` reviewer for each task review and scoped
  re-review.
- Preserve fresh context for the broad final review.
- In fix rounds 1–3, resume the original implementer through `send_message`
  when controls permit. If follow-up is unavailable, dispatch a fresh
  implementer with the task brief path, report-file path, and open findings.
- Keep the report file as persistent memory either way. Rounds 4–5 use a fresh
  implementer on a more capable model according to the skill, and every fix round
  receives a fresh scoped re-review.

When Team is enabled, these same fresh workers are teammates in the ordinary
tree and can own shared tasks. When Team is disabled, their creation, discovery,
messaging, and completion semantics are unchanged; only the shared board is
unavailable. Team is optional for SDD and must not replace fresh-worker
isolation with persistent-role reuse.

Accept every SDD task from its actual delivery and evidence, not from a child
ending or a board status. When a result arrives, read its completion notice or
the closing message standing in for it, then check the commit, changed files,
tests actually run, report, and ledger against the task's acceptance criteria.

`completed` means the turn ended normally, not that the work is right. The child
grades its own work from the inside; the controller checks the same claim from
the outside against the artifacts.

When Team is enabled and the task has a shared entry, read its latest status and
revision after acceptance before synchronizing the board:

- If the implementer already accepted and completed its task, the controller
  verifies the delivery and record without repeating `complete`.
- If the task is still `in_progress` and the controller confirms acceptance, its
  owner or the root Lead completes it with the latest revision.
- If delivery failed, the stop reason is not `completed`, or evidence is missing
  or unreconciled, do not complete it; record the actual blocker or gap.

When Team is disabled, there is no shared board to write. Perform the same
acceptance and closure in the plan ledger and report without simulating
`team_task_*` operations.

Append fix-round work and re-review evidence to the report. A task already
accepted and complete stays complete without redundant reopen/complete writes.
If later acceptance shows that the original delivery did not meet its criteria,
handle the real work gap instead of letting the board status conceal it.

For a large planned fan-out, `workflow` runs a JavaScript orchestration script
whose `agent`, `pipeline`, `parallel`, and phase facilities coordinate many
subagent runs. Workflow owns its orchestration and result collection; Team mode
does not turn the script into a shared task plan or automatically assign its
internal runs on the board. Use it when the plan calls for that scale rather
than reproducing it with manual polling. Use `ralph` only for an explicit Ralph
or fresh-agent iterative-execution request.

#### Cheaper orchestration for subagent-driven development

The controller session is the most expensive seat in a
`subagent-driven-development` run: it reads every dispatch result and every
report, and it usually runs on the session's most capable model. dsh can run the
whole loop one layer down.

When your human partner asks for it — or says the session model is too expensive
to spend on coordination — dispatch ONE orchestrator `subagent` with the plan
path and the instruction to run `subagent-driven-development` end to end. Give
that call a mid-tier `model` and its `provider` when those route fields are
visible; otherwise use the inherited or configured route. The configured
delegation depth must allow the orchestrator to create its own implementers and
reviewers. Do not assume nested delegation is available when the depth cap has
already been reached.

The orchestrator dispatches its own workers according to the skill's Model
Selection guidance. The workspace and ledger live on disk, so no state is lost
to the extra layer. The orchestrator's final message must carry the **"Rulings I
made"** list verbatim. Relay that list to your human partner; do not summarize it
away.

Do this only for a whole plan. Nesting a single task's dispatch buys nothing and
adds a seat. Team mode does not change this orchestration route.

### 2. Agent Teams shared task board

Agent Teams ships with base-backed profiles. It is a per-root-Session mode, not a
separate experimental profile or a second delegation system. The root Session's
saved selection controls Team tools and guidance throughout its live subagent
tree.

#### Mode selection and scope

New root Sessions, including ordinary forks, default to Team mode off. The root
conversation's Team menu switch saves the selection and preserves it across
restarts. Descendants use their live root's current mode rather than saving
independent selections. An ordinary fork is an independent root and does not
inherit the previous root's enabled state.

The standard bundle's `defaultEnabled` remains false. A deployment can set it to
true for new roots before their first model step; an existing saved selection
takes precedence, and resuming never reapplies the default. For compatibility, a
historical task board without a saved selection remains enabled.

Enabling Team adds only these tools and the shared-task policy:

- `team_task_create`
- `team_task_list`
- `team_task_get`
- `team_task_update`

Creation, discovery, messaging, inbox waiting, and optional interruption remain
the ordinary subagent tools described above. Every root and descendant in an
enabled tree receives the same four task schemas and task policy.

Disabling Team hides those four tools and Team guidance from subsequent steps
throughout the tree. It **retains subagents and task records**, leaves ordinary
controls and `wait_agent` available, and re-enabling restores the existing
board. Task-board operations reject while disabled. An admitted operation
finishes; queued work checks the current mode when it starts. Team operations
require a live root.

The root switch appends the selection before flushing persistence. If that flush
fails, the appended selection remains active; retrying the same selection
flushes without another mode record.

#### Team task tools

| Tool | Capability while Team is enabled |
| --- | --- |
| `team_task_create` | Creates one unowned pending task with a subject, complete details and acceptance criteria, optional blocker task ids, and optional advisory workspace-relative write scopes. The default board limit is 256 non-deleted tasks. |
| `team_task_list` | Lists non-deleted tasks with owner, revision, blockers, readiness, and write-scope-overlap warnings. Supports exact `status`, `owner`, `unowned`, and `ready` filters plus cursor/limit pagination. `owner` and `unowned` cannot be combined. The default limit is 50 and the maximum is 100. |
| `team_task_get` | Reads the complete latest value of one task before changing or executing it, including a deleted task's retained tombstone. |
| `team_task_update` | After reading the latest task status and revision, uses `expected_revision` for compare-and-set actions: `claim`, `release`, `edit`, `set_dependencies`, `complete`, `reopen`, `reassign`, and `delete`. Any member can claim a ready unowned task; other ordinary mutations require the task owner or root Lead, and only the root Lead can `reassign`. `complete` applies only to an accepted `in_progress` task, and `reopen` only to a `completed` task. A child finishing never changes task status automatically. A stale revision or illegal transition fails; read the task again before deciding what to do next. |

Task `owner` arguments accept `lead`, a full root-relative name such as
`reviewer/checker`, or a Session id. Results report the assigned name when one
exists. The root can reassign to itself or any reachable continuable descendant;
other agents claim ready tasks themselves. Historical roster records grant no
authority.

#### Shared-task workflow and dependencies

Use the shared-task workflow in this order:

**list → get → claim with the current revision → perform the work → complete
with the latest revision.**

A task is ready only when all its blockers are complete. Readiness never starts
or wakes its owner. Dependencies order work; they do not create agents or assign
execution. Inactivity, interruption, process exit, and failed work do not
automatically release ownership.

After changing a task, explicitly message any agent that needs to act on the
update. Task changes neither deliver a message nor wake an idle agent.

The root Lead obtains the deliveries required for its final answer and keeps the
final report consistent with the board and actual artifacts. This work advances
through completion notices and batch acceptance, not by keeping one turn running:
end the turn and let the notices resume it. A teammate below the root follows
the Team role exception instead: it must keep its turn open with `wait_agent`
while it waits for a child it dispatched.

#### Shared work items and batch coordination

`team_task_*` maintains shared coordination records owned by the root Session;
`todo_write` maintains each calling agent Session's own checklist. There is no
automatic synchronization, parent-child hierarchy, or completion roll-up between
them.

The board does not prescribe plan-level or execution-level granularity. A work
item can be shared whenever other agents need to discover, claim, wait for,
resume, or independently accept it. Implementation, review, fixes, and re-review
can each have their own entries when they need independent coordination; a large
number of cards is not automatically a coordination failure.

A solo task with no shared coordination needs does not require a Team entry,
whether the root or a child performs it.

Every shared work item needs concrete deliverables and acceptance criteria. Read
existing tasks before creating one to avoid duplicating the same work. When scope
changes, prefer reading and editing the existing entry. Continue to update board
status explicitly through the authorized revision and legal state transitions.

Team does not create a project-stage hierarchy. If the lead chooses to represent
project stages in its own Todo, that is a local organizational convention. Team
entries can reference those stage names in their subject or description, but the
runtime does
not aggregate them automatically. The lead checks all required deliveries and
acceptance evidence for a stage before marking it completed; one completed Team
card is not enough. A lead that is not coordinating a project needs neither this
stage system nor a Team mapping for its solo tasks.

Run each batch through this cycle:

1. **Dispatch.** Start the currently ready implementers, reviewers, or other
   children, and record their mappings to shared work items, acceptance criteria,
   and expected artifacts. Create or update Team entries according to actual
   coordination needs, not mechanically for every new role or execution round.
2. **Advance.** While children run, continue independent work or dispatch
   follow-up tasks whose dependencies have been satisfied.
3. **Yield the turn.** When no other work can advance and only child results
   remain, end the turn. Completion notices wake the parent when results arrive.
   A Team role below the root yields only after the children it must hear from
   have reported; otherwise it keeps its turn open with `wait_agent`.
4. **Accept.** Read each completion notice belonging to the batch; when the
   notice omits closing text, read the child message standing in for it. Check
   commits, files, tests, reports, and the ledger against acceptance criteria.
5. **Synchronize.** With Team enabled, read each related task's latest status and
   revision, then update the board from the actual acceptance result. With Team
   disabled, update the plan ledger and report instead.
6. **Start the next batch.** After acceptance and synchronization, dispatch tasks
   whose dependencies are now satisfied. If no new work is executable, end the
   turn and let the remaining notices resume it. The root Lead ends the turn
   here; a teammate that is still owed a child's result keeps its turn open with
   `wait_agent` instead.

The board is a shared durable record; not every entry must be written by the root.
Implementers can claim and complete tasks, and other members can update entries
within their authority. The root reads and reconciles the latest shared state. It
does not infer completion from a child's `running` or `inactive` status or repeat
a state transition another member already completed correctly.

Synchronize according to actual task state:

- A delivered task still `in_progress` is completed after acceptance.
- A task already marked `completed` by its implementer or another member has its
  evidence checked without another completion write.
- A pending task cannot be completed directly. When work was absorbed, reshaped,
  or is no longer needed, choose `edit`, a legal reassignment/claim path, or
  `delete` according to the intended outcome.
- A failed, abnormal, or unreconciled delivery stays incomplete, with the reason
  recorded in the task description, report, or ledger.
- Task writes do not send inbox messages. When another agent must act on an
  update, explicitly notify it with `send_message`.

Before the final answer, read the whole board and reconcile it with `git log`,
the plan ledger, reports, reviews, and audits. Every `completed` entry needs
corresponding delivery evidence; every incomplete entry must name a real blocker,
unfinished work, or an explicitly reported gap.

If Team is disabled, the board is unreachable, or a revision conflict remains
unresolved, the final answer lists the entries that could not be synchronized and
why. The plan ledger and actual artifacts remain evidence of work state; do not
describe the board as synchronized when it is not.

#### Shared workspace safety

The root and all descendants in the tree share the same working directory and
filesystem, and edits are immediately visible. Team does not provide separate
worktrees, filesystem locks, remote members, or automatic merging.

Split write work into disjoint scopes and record expected write scopes on shared
tasks. Overlap produces warnings, not locks or write authorization. If a file
operation returns `FS_STALE_VERSION`, read the current file, rebase the intended
change onto it, and retry.

Prefer `read`, `edit`, and `write` for file changes. Bash, formatters, code
generators, and external scripts are not fully protected by the filesystem
version guard, so coordinate them explicitly. The root reviews the final diff
and runs the tests.

#### Team mode and Superpowers skills

Team mode adds shared-task coordination to ordinary subagent work; it does not
replace the lifecycle required by a skill. Fresh SDD implementers, reviewers,
re-reviewers, and final reviewers remain fresh `subagent` children in either
Team state. Use the board when shared ownership and dependencies help, but do
not require Team for SDD and do not treat task readiness as a dispatch trigger.

Workflow and Ralph remain independent execution surfaces. Their presence does
not imply that Team is enabled, and Team mode does not move their orchestration
onto the shared board automatically.

## Goal lifecycle and human authority

Only `phase: "active"` and `activation: "armed"` goals continue automatically.
The goal tools' returned state is authoritative: narrating creation, completion,
blockage, or pause changes neither the goal phase nor its activation. To close a
goal, read its latest state, call the appropriate `update_goal` transition, and
verify the result.

### Create or change a goal

`get_goal` reads the current goal. `create_goal` creates one only when the calling
agent is a runtime root and its current open turn contains a `user/message` whose
`source.kind === "user"`. The `update_goal` actions `edit`, `pause`, and `resume`
also require direct-human authority, subject to their own state rules. A subagent
cannot create a goal even if its prompt quotes a human request or it receives the
request through `send_message`.

A choice submitted through `ask_user_question` can approve the selected work, but
it does not grant goal-lifecycle authority. A blocking question returns the answer
as an ordinary `tool/result`. A late answer to a timed question arrives as a
`user/message` with `source.kind: "user-question-reply"`, not `"user"`. Neither
form satisfies `create_goal` or the other direct-human operations.

Authority depends on the events in the current open turn, not on whether the model
has just interacted with the user. A turn triggered by `agent-message`,
`subagent-settled`, a schedule, or a goal round does not gain direct-human
authority by subsequently asking a question. Moving `create_goal` before the
question does not help either: without a `source.kind === "user"` message in the
current open turn, the call is unauthorized regardless of call order.

If `create_goal` is rejected, no goal has been created. Do not retry the same
unauthorized call, do not claim that automatic goal continuation is active, and
do not treat this authorization rejection as a tool malfunction. When the human
has approved the work itself, continue through an ordinary plan, Todo, Team task,
and report without a goal. If automatic goal continuation is genuinely required,
explain that a new direct human instruction in the runtime-root Session is needed.
Do not use `blocked`: no goal exists to block.

### Complete or block a goal

When the whole objective is achieved and supported by complete acceptance
evidence:

1. If the current goal id and revision are unknown, call `get_goal` first.
2. Call `update_goal` with `action: "complete"` and the latest revision.
3. Confirm `phase: "complete"`; also confirm `activation: "disarmed"` before
   claiming that automatic continuation has stopped.

When a concrete, persistent condition prevents further progress, do not merely
describe the blocker in the final answer. Close the goal as blocked:

1. Call `get_goal` to read the current id, revision, rounds started, and
   activation.
2. Call `update_goal` with `action: "blocked"` and the latest revision. In
   `blocked_reason`, name the concrete missing condition and the external input
   or permission required to continue.
3. Confirm `phase: "blocked"` and `activation: "disarmed"` before reporting that
   the goal is blocked and automatic continuation has stopped.

Automatic goal rounds enforce a configured minimum consecutive-round count before
`blocked` is accepted; the default of three consecutive goal rounds applies when
the deployment does not override it. If the call is rejected because the threshold
is unmet or for any other reason, the goal has not become blocked. Do not claim
that it has, and do not repeat the same ineligible call without changing the
condition. Continue other useful work or ask the user for the missing input, a
decision, or an explicit human pause. When an automatic round becomes eligible,
use the tool to make the blocked transition instead of narrating the blocker again.

`blocked` is for a real, persistent impediment to the objective. It is not for a
user who wants to restart, continue later, or stop automatic advancement
temporarily.

### Pause on a direct human request

When a top-level user directly asks to pause, handle it in the **same turn that
contains that human message**:

1. If the current goal id and revision are unknown, call `get_goal` first.
2. In that same turn, call `update_goal` with `action: "pause"` and the latest
   revision.
3. Confirm `phase: "paused"` and `activation: "disarmed"` before telling the user
   that the goal is paused and automatic continuation has stopped.

Do not postpone pausing until a subagent completion notice, an automatic goal
round, or another background event triggers a turn. Those turns do not contain
top-level human authority, so the runtime rejects `pause`.

If pause was not executed or was rejected, the goal must not be treated as
paused. Report its actual state and ask the user to pause through a new direct
human instruction or the Host control. Do not repeat the same unauthorized call
in later automatic rounds, and do not use `blocked` as a substitute for a human
pause.

## Todo lists

`todo_write` maintains the calling agent Session's own checklist. Its meaning is
determined by the Session's current responsibility, not by its root or child
position in the agent tree.

A root coordinating a multi-stage project can use it to maintain a project-level
stage plan. A root performing a small solo task can use it simply for personal
execution steps, without creating a project-stage system or Team entry. Children
use it for their own execution checklists in the same way.

Whatever organizational style is used, `todo_write` is not the Agent Teams shared
board. It cannot replace `team_task_*`, cross-agent ownership, shared
dependencies, or delivery acceptance records, and it never synchronizes with Team
entries automatically. Project progress and acceptance claims need supporting
artifacts, reports, and ledgers, not only checked Todo items.

Every call submits the complete list and replaces the Session's previous list;
omitted entries are deleted. Content must be nonempty and unique. When task
status changes, submit the whole list again rather than only the changed item.

The deployment configuration controls whether multiple entries may be
`in_progress`. Without parallel work, a list contains at most one; a call with
more is rejected as a whole and appends no partial result. When parallel work is
allowed, mark every entry actually being worked on in parallel as `in_progress`.

Each agent Session owns independent list state. A child's write does not change
its parent's current list, and a parent's write does not change its child's.
`subagent_fork` can inherit the parent's textual conversation history, but it does
not share the parent's live `todos` state.

The `todos` projection keeps the finished checklist visible through the end of
its turn and clears when the next turn starts. Write the complete list again when
a new turn needs a visible plan. Keep durable cross-turn plans, progress, and
acceptance evidence in plan documents, reports, or ledgers rather than relying
only on this projection.

There is no dedicated `todo_read` tool. `todo/write` events remain in the Session
log; when the composition provides event tools such as `session_event_search` or
`session_event_read`, they can read historical writes, but doing so does not
restore the cleared `todos` projection.

If `todo_write` is absent, check whether the preset exposes it through the
`run_code` (PTC) generated SDK. When it cannot be called, continue recording work
in the plan document or ledger instead of simulating an unavailable tool.

## Background work

Long shell commands and ordinary subagents run concurrently and report back by
notice. `bash` / `pwsh` take `run_in_background: true`; an ordinary `subagent`
returns `started subagent <name>` at once and never waits for the child. A
finished job posts a completion notice into the session. If this session is
still open when an ordinary child finishes, the runtime delivers its completion
notice, including the final answer unless the child sent you a message just
before finishing; in that case, the child's closing message carries the result.
A parent whose Session has closed does not receive automatic delivery, so do not
assume a notice was queued: after reconnecting, use the child's available
Session history or ask a continuable child for the result with `send_message`. A
busy agent receives a delivered notice on its next step, and an idle one is
woken by it.

So: **the wait is the turn ending, not a timer inside it.** When nothing but an
ordinary child's result is left, end your turn; the notice starts the next one.
`job_output` (`wait: true` only when genuinely blocked), `job_list`, and
`job_kill` are for collecting, listing, and cancelling work — not for watching
it.

The exception is a Team role below the root: its activation ends when its turn
ends, so it keeps the turn open with `wait_agent` until the child's notice
arrives. Root delegation and non-Team subagent lifecycle are unchanged.

`wait_agent` answers one question — is there new input for me right now? — and
reports only `timedOut`. Use it when you asked for a message and the next step
cannot proceed without the reply; it is not a wait for another agent's status or
a Team task change, and it must not become a busy-polling loop. The Team role
exception above is the only case that requires repeated waits: the role is not
polling for status, it is keeping itself resident so the runtime can deliver the
notice.
