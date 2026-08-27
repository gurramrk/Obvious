# Obvious — Agent Guide

Repository: **gurramrk/Obvious** (github.com/gurramrk/Obvious)

## Status: empty repository

This repository is currently **empty**. As of 2026-08-27 it contains no
application code, no dependency manifests, no Dockerfile/Compose/Makefile,
and no guidance docs — verified via `git ls-files` (no tracked files), a
filesystem scan (`find . -maxdepth 2` → only `.git/`), and the GitHub API
(`isEmpty: true`, no default branch ref).

Because nothing exists to run, this guide deliberately makes **no stack
claims, documents no commands, and lists no ports**.

## What agents should do here

- Do not infer a framework, language, runtime, or package manager — none is
  detectable.
- Do not attempt to install, build, run, or test anything — there is nothing
  to run yet.
- Treat any code that appears in this repository as new; the next setup run
  will document it.

## Intentionally omitted contract files

- `.obvious/codebase-map.md` — omitted: there is no code to map.
- `.obvious/skills/local-dev/SKILL.md` — omitted: there is no local dev
  environment to describe.

## Next setup run

Once application code lands in this repository, the next onboarding/setup run
will populate this file with the detected stack, setup/dev/test commands, a
codebase map, local verification steps, and sandbox snapshot information, and
will add the omitted files listed above.
