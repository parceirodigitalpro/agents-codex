# Agents Codex

A practical global `AGENTS.md` template for Codex users who want better implementation quality without unnecessary token or credit usage.

This template is designed for beginners and small teams who want Codex to work with:

- selective context reading;
- short coverage checks before implementation;
- business-rule validation, not only `lint` or `build`;
- anti-loop behavior;
- proportional testing;
- safer handling of deploy, SSH, VPS, production, and credentials.

## Why this exists

A common problem with coding agents is that they often say a task is complete after running technical checks such as:

```bash
typecheck
lint
build
git diff --check
```

Those checks are useful, but they do not prove that the requested business behavior actually works.

For example, a UI can compile successfully while still showing the wrong status, missing a button, using the wrong route, or failing to reflect saved data.

This template tells Codex to validate the actual requested behavior using the cheapest reliable method.

## Installation

### Windows

Create or edit:

```text
C:\Users\YOUR_USER\.codex\AGENTS.md
```

Copy the contents of [`AGENTS.md`](./AGENTS.md) into that file.

### macOS/Linux

Create or edit:

```text
~/.codex/AGENTS.md
```

Copy the contents of [`AGENTS.md`](./AGENTS.md) into that file.

## Optional RTK setup

If you use RTK or another terminal-output reducer, keep it in a separate file, for example:

```text
C:\Users\YOUR_USER\.codex\RTK.md
```

Then add this line at the top of your local global `AGENTS.md`:

```markdown
@C:\Users\YOUR_USER\.codex\RTK.md
```

For a Windows example, see:

- [`examples/windows/AGENTS.with-rtk.md`](./examples/windows/AGENTS.with-rtk.md)
- [`templates/RTK.md`](./templates/RTK.md)

RTK is optional. The main `AGENTS.md` works without it.

## Recommended usage

Use this global file together with project-level files:

```text
~/.codex/AGENTS.md              # Global Codex behavior
/repo/AGENTS.md                 # Repository rules
/repo/apps/my-app/AGENTS.md     # App-specific rules
```

The global file should define how Codex works.

The repository file should define how the project works.

The app-level file should define local architecture, commands, conventions, and constraints.

## Main principles

### 1. Read selectively

Codex should not scan the whole repository by default.

It should read the minimum required docs and search for terms related to the task.

### 2. Validate behavior, not only code health

`lint`, `typecheck`, and `build` are not enough when the task involves a business rule, user flow, UI state, button, label, route, form, or status.

### 3. Use proportional validation

Browser validation is useful, but it should not run for every task.

Use it only when the task depends on visible UI or user interaction.

### 4. Avoid loops

If the same path fails twice, Codex should stop and reassess instead of burning time and credits.

### 5. Stop before risky actions

For SSH, VPS, deploy, production, credentials, database changes, or expensive operations, Codex should read the documented operational path first and stop if the next step is risky or unclear.

## License

Use, adapt, and share freely.
