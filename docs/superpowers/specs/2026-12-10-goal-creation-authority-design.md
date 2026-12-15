# Goal Creation Authority Documentation Design

## Intent and why

A root-agent turn triggered by an agent message can call `ask_user_question`, receive a real human choice, and still fail `create_goal`. The human choice authorizes the selected work, but it does not add goal-lifecycle authority to the open turn. Superpowers 1.2.6 explains completion, blocking, and pause, but not this creation boundary, leaving models to guess that the tool is broken or retry the call.

## Goals

- Explain the runtime-root and current-open-turn requirements for `create_goal`.
- Distinguish business approval through `ask_user_question` from `source.kind === "user"` goal authority.
- Give a safe next action after rejection: no repeated call, no false creation claim, continue without a goal or request a new direct human instruction.
- Preserve the existing completion, blocking, pause, subagent, Team, and Todo guidance.

## Non-goals and anti-goals

- Do not change DSH, `ask_user_question`, goal authority, or automatic continuation.
- Do not suggest calling `create_goal` before asking as a workaround in a non-human turn.
- Do not describe a question answer as lacking business approval; it lacks goal-lifecycle authority only.
- Do not rewrite unrelated tool-mapping content.

## Constraints

- Base: upstream `main` at Superpowers 1.2.6.
- English master: `references/dsh-tools.md`.
- Generated copy: `skills/using-superpowers/references/dsh-tools.md`, produced only by `node scripts/generate-artifacts.mjs`.
- All repository writes are performed by the root agent. DS subagents perform read-only verification only with `magpie/workbuddy/deepseek-v4.1-flash` and `high` reasoning.
- No push or PR without separate authorization.

## Approaches

1. **Document current runtime behavior (selected).** Extend the Goal lifecycle section and add narrow bootstrap regression checks. This fixes the model-facing guidance without changing runtime authority.
2. Change DSH to grant goal authority from question answers. Rejected for this project: it is a runtime security/policy change, not plugin documentation.

## Design

- Change the Goal mapping row to link to `Goal lifecycle and human authority`.
- Rename `Goals and human pause` accordingly and add `Create or change a goal` before the existing completion/blocking subsection.
- State that `create_goal` requires a runtime root and a current open turn containing `user/message` with `source.kind === "user"`.
- State that `edit`, `pause`, and `resume` use the same direct-human authority family, without turning this into a full Goal tutorial.
- Explain that blocking question answers are ordinary `tool/result` records and timed late answers use `user-question-reply`; neither grants goal-lifecycle authority.
- Explain that turns triggered by `agent-message`, `subagent-settled`, schedules, or goal rounds cannot be upgraded by subsequently asking the user.
- After rejection, do not retry the same unauthorized call or claim a goal exists. Continue approved work through ordinary plans/tasks/reports, or request a new direct human instruction when automatic goal continuation is actually required.
- Leave the existing complete/blocked/pause subsections unchanged except for their surrounding heading hierarchy.

## Verification

- Add a narrow bootstrap regression test for the new authority contract and watch it fail before editing the master.
- Independently pressure-test five consumer scenarios: direct root human input; agent-message plus question answer; timed `user-question-reply`; non-human turn with no call-order workaround; rejection handling without retry or false claims.
- Independently compare the final wording with installed DSH RC5 source.
- Run `npm run verify` and verify all generated artifacts match.

## Builder latitude

The builder may choose concise English wording and exact paragraph breaks, provided every required authority rule and rejection behavior is explicit and no unrelated section changes.
