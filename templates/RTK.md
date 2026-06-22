# RTK - Terminal Output Control for Codex on Windows

## Purpose

Use RTK to reduce noisy terminal output while Codex works.

This file is optional.

Use it only if RTK is installed in your environment.

## Main rule

Whenever the command is an executable binary, prefix it with `rtk`.

Correct examples:

```powershell
rtk git status
rtk git diff
rtk npm run build
rtk npm run lint
rtk npm run typecheck
rtk pnpm install
rtk node script.js
rtk python script.py
```

## Decision rule

Before running any command, classify it:

1. Is it an executable binary? Use `rtk <command>`.
2. Is it a PowerShell cmdlet or internal command? Use `rtk powershell -NoProfile -Command "<command>"`.
3. Is it interactive? Do not use RTK.
