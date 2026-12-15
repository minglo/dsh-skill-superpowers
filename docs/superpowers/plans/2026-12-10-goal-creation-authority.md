# Goal Creation Authority Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use subagent-driven-development (recommended) or executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Explain why question-card approval does not authorize `create_goal`, and give models a safe rejection path.

**Architecture:** Extend the existing Goal mapping chapter without changing runtime behavior. A narrow bootstrap regression test guards the guidance, while independent consumer-scenario and source reviews test whether the prose actually resolves the observed failure.

**Tech Stack:** Markdown, Node.js `node:test`, existing artifact generation scripts.

**Spec:** `docs/superpowers/specs/2026-12-10-goal-creation-authority-design.md`

## Global Constraints

- Base is upstream `main` at Superpowers 1.2.6, commit `10996ca692f24580a486f903ac4bb5fbc5b2bd1e`.
- Only the plugin repository changes; never modify DSH runtime behavior.
- `references/dsh-tools.md` is the sole English master.
- Generate `skills/using-superpowers/references/dsh-tools.md` with `node scripts/generate-artifacts.mjs`.
- The root agent performs every repository write. DS subagents are read-only verifiers using `magpie/workbuddy/deepseek-v4.1-flash` with `high` reasoning.
- Do not push or create/update a PR without separate user authorization.

## Review Focus

- Direct root human turn: `create_goal` remains allowed when the open turn contains `source.kind === "user"`.
- Agent-message turn plus question answer: the answer is a tool result and does not add creation authority.
- Timed late answer: `user-question-reply` also fails the direct-human test.
- Non-human turn call order: moving `create_goal` before the question cannot create authority.
- Rejection handling: no repeated unauthorized call or false creation claim; complete/blocked/pause behavior remains intact.

---

### Task 1: Goal creation guidance and bootstrap regression

**Files:**
- Modify: `references/dsh-tools.md`
- Modify: `tests/test-plugin.mjs`
- Generate: `skills/using-superpowers/references/dsh-tools.md`

**Interfaces:**
- Consumes: the approved design and installed DSH RC5 authority behavior.
- Produces: a `Goal lifecycle and human authority` bootstrap section containing `Create or change a goal`; no code API changes.

- [ ] **Step 1: Record the clean baseline**

Run `npm run verify`. Expected: all artifacts match; 18 tests pass and one Windows executable-bit test skips.

- [ ] **Step 2: Write the failing bootstrap test**

Add `test('the bootstrap explains goal creation authority and question-answer limits', ...)` after the existing tool-mapping bootstrap test. Mount the plugin and assert the rendered bootstrap contains the new heading plus literal markers for `create_goal`, `source.kind === "user"`, `ask_user_question`, `tool/result`, `user-question-reply`, `agent-message`, `subagent-settled`, and the no-retry rule. This is a smoke check; Task 2 tests consumer behavior.

- [ ] **Step 3: Watch the new test fail**

Run `node --test --test-name-pattern="goal creation authority" tests/test-plugin.mjs`. Expected: FAIL because `Goal lifecycle and human authority` is absent from the old mapping.

- [ ] **Step 4: Rewrite only the Goal mapping row and chapter opening**

Change the mapping link to `Goal lifecycle and human authority`, rename the Goal chapter, and insert `Create or change a goal` before `Complete or block a goal`. Include every authority and rejection rule in the spec. Keep the existing completion, blocking, and pause prose unchanged apart from heading depth required by the inserted subsection.

- [ ] **Step 5: Generate the synchronized copy**

Run `node scripts/generate-artifacts.mjs`. Expected: the using-superpowers reference is regenerated from the English master.

- [ ] **Step 6: Watch the new test pass and run the full suite**

Run the focused test, then `npm run verify`. Expected: focused PASS; all artifacts match; 19 tests pass and one skips.

- [ ] **Step 7: Review and commit**

Inspect `git diff` for scope and generated-copy consistency. Commit as `docs: explain goal creation authority`.

### Task 2: Independent consumer and source verification

**Files:**
- Read-only review of every Task 1 change and the installed DSH RC5 sources.
- Any correction is written by the root agent under Task 1's file scope.

**Interfaces:**
- Consumes: Task 1 commit and the Review Focus scenarios.
- Produces: cited scenario verdicts and severity-ranked findings; no reviewer-written artifacts in the repository.

- [ ] **Step 1: Dispatch a fresh DS consumer-scenario verifier**

Ask for an explicit verdict on every Review Focus scenario, quoting the final document locations used. Expected: all five scenarios have an unambiguous action and no call-order workaround.

- [ ] **Step 2: Dispatch a fresh DS final source reviewer**

Compare the complete diff with installed DSH RC5 `dsh-tool-goal`, `dsh-tool-ask-user`, and `dsh-user-questions` sources. Expected: no Critical or Important findings; existing complete/blocked/pause guidance remains consistent.

- [ ] **Step 3: Resolve findings and reverify**

The root agent grades findings. Any accepted Critical/Important correction gets its own RED→GREEN check followed by `npm run verify`; commit the fix separately. Deferred minors are recorded explicitly.

- [ ] **Step 4: Deliver for local-link testing**

Confirm a clean worktree, final commit id, artifact consistency, and full verification output. Preserve the branch and worktree. Do not push or open a PR.
