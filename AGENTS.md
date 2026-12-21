# AGENTS.md — at3am-release

## What this repo is

Public release pipeline. Apache-2.0 for the workflows. Dan is the only operator. The factory App is not installed here. No headless agent runs in this repo.

## Layout

| Path | Owns |
|---|---|
| `.github/workflows/` | Release, signing, rollout. Not added in this hygiene PR. |
| `docs/` | Architecture notes |

## How to test

```bash
test -f AGENTS.md && echo ok
```

## Write scopes

No agent role may write this repo. Dan only.

## Protected paths

`.github/**` and `CODEOWNERS`.

## Conventions

Nothing is signed or published before Dan approves the `edge` or `lts` environment.

## Definition of done

Hygiene files present. No agent workflows.
