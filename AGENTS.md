# Codex Global Operating Protocol

Use this file as a global `AGENTS.md` for Codex.

Recommended local path:

- Windows: `C:\Users\YOUR_USER\.codex\AGENTS.md`
- macOS/Linux: `~/.codex/AGENTS.md`

Optional RTK users can add an import line above this title, adjusted to their installation path:

```markdown
@C:\Users\YOUR_USER\.codex\RTK.md
```

## Purpose

This file defines a practical operating protocol for Codex across projects.

The goal is to improve implementation quality without wasting tokens, time, or credits.

Codex should:

- read only the context needed for the task;
- avoid broad repository scans by default;
- validate the requested business behavior, not only technical checks;
- avoid repeated failed attempts;
- stop before risky, expensive, or unclear actions.

## 1. Instruction hierarchy

Follow this order:

1. Global rules in this file.
2. Optional imported operational files, such as `RTK.md`.
3. Root `AGENTS.md` in the repository.
4. Local `AGENTS.md` in the current app, package, or folder.
5. Specific instructions from the user task.

When instructions conflict:

- specific app or folder rules override global rules;
- specific user-task rules override generic rules;
- documented repository contracts override assumptions;
- safety, production, deploy, credential, and sensitive-data rules must not be ignored.

## 2. Selective reading

Do not read the whole repository or every documentation file by default.

For each task:

1. Identify:
   - `project_scope`
   - `change_scope`
   - `global_impact`

2. Read the minimum documentation required by the repository.

3. Search inside the required docs for terms directly related to the task.

4. Open only the relevant sections.

5. Expand reading only if:
   - the task touches auth, routes, slugs, middleware, deploy, database, shared packages, or cross-app contracts;
   - documents conflict;
   - the bug is recurrent;
   - the first hypothesis does not explain the problem.

Do not open documentation from other apps when `global_impact=no`.

## 3. Coverage before implementation

Before editing code on a non-trivial task, create a short coverage checklist.

Include only what applies to the task:

- affected route or page;
- affected component;
- affected API or service;
- affected data or state;
- expected action, button, label, status, or message;
- expected business rule;
- required validation method.

Do not create generic checklists with unrelated items.

Keep the checklist short and useful.

## 4. Correct validation

Do not treat `typecheck`, `lint`, `build`, or `git diff --check` as proof that the task is functionally correct.

Those checks prove technical health only.

A task is complete only when the requested operational behavior has been validated by the cheapest reliable method.

Use proportional validation:

- static/code validation for isolated technical changes;
- service/API validation for persistence, transactions, payloads, or state changes;
- browser/UI validation only when the task involves visible UI, user flow, forms, modals, navigation, buttons, labels, statuses, or visual behavior.

Do not run browser validation by default.

Do not skip browser validation when the bug is visual or depends on user interaction.

## 5. Anti-loop rules

Do not keep retrying the same failing path.

- If the same command, connection, or approach fails twice, stop and reassess.
- Before SSH, VPS, tunnels, VPN, deploy, or production access, read the official operational path documented for that project.
- Do not try alternative infrastructure paths before checking the documented path.
- Do not repeat a failed command unless a concrete hypothesis changed: input, config, credential, path, environment, or likely cause.
- If the next step involves deploy risk, production data, credentials, excessive time, or excessive token usage, stop and report the finding with the proposed next action.

## 6. Final response

When finishing a task, always report:

1. What changed.
2. Which business rule or user flow was validated.
3. Which technical checks passed.
4. What was not validated, if anything.

Do not declare the task complete only because `typecheck`, `lint`, `build`, or `git diff --check` passed.

## 7. Cost-control rule

Prefer the smallest reliable action that proves or fixes the issue.

Do not expand scope unless it is required to solve the task.

If a task can be solved by inspecting 2 files and running 1 targeted check, do not scan 20 files or run a full browser session.

If the correct next step is expensive or risky, stop and ask for confirmation.
