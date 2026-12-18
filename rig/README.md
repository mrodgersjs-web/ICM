# RIG layer: `/icm-project`

`rig/` is the RIG layer over upstream `NathanForster/ICM`. Upstream is a **templates
library**, not an agent skill: three project templates plus an optional overlay, and the
instructions an AI agent follows to generate a project instance. This layer turns that
library into a callable skill for Aside, Antigravity, and any agent that reads
`SKILL.md`.

Upstream's `Templates/`, `Examples/` and the methodology PDF/PPTX are unchanged.
Upstream merges stay clean; only `rig/` is RIG-owned.

## What it adds

- **`/icm-project`** — the callable skill. Three modes: create a project instance, run
  the one-minute demo, operate a running instance.
- **Seven RIG invariants** on top of upstream's method: upstream stays untouched; the
  template choice is made and recorded before any file is generated; the upstream
  done-test runs before "done" is claimed; a generated instance goes in its own repo;
  the `.gitignore` is reviewed before the first commit; requirement traceability holds;
  nothing outward without approval.
- **A verified trap list**, including the overlay merge trap (its `CONTEXT.md` §5 and
  §6 are examples that break routing if copied over the base file), the fact that
  `.icm-runner.py` is a dotfile that naive globs miss, and the `.gitignore`-first
  commit order.

## Install

```bash
# Aside: canonical skill folder plus the menu symlink
cp -R rig /Users/rig128gb/.aside/u/0/skill-library/icm-project
ln -sfn ../../skill-library/icm-project /Users/rig128gb/.aside/u/0/skills/user/icm-project

# Antigravity / Codex / Gemini CLI
cp -R /Users/rig128gb/.aside/u/0/skill-library/icm-project ~/.agents/skills/icm-project
ln -sfn ~/.agents/skills/icm-project ~/.gemini/antigravity/skills/icm-project
~/.rig/bin/antigravity-sync-commands.py
```

## Use it

```
/icm-project create a project instance
/icm-project run the demo
/icm-project operate this instance
```

## The templates it wraps

| Template | Use it when |
|----------|-------------|
| `generic-agent-oriented-ICM/` | General work: content, software, business operations, documentation |
| `systems-engineering-ICM/` | Engineering-heavy and governance-heavy work: requirements, standards, risk, compliance, V&V, decision logs |
| `demo-simple/` | A one-minute live demo. Not for real projects |
| `advanced-options/` | An overlay, not a base. Merged onto one of the two base templates |

## Provenance

- Fork: `https://github.com/mrodgersjs-web/ICM`
- Upstream: `https://github.com/NathanForster/ICM` (MIT, Copyright (c) 2026 Nathan Forster)
- Upstream pinned at `aa2b0c7` (2026-12-16)
- Companion: `https://github.com/NathanForster/SE-Deliverables` (MIT, pinned `73724bc`) —
  optional DoD deliverable definitions, cloned beside a project under `.ai/`, never
  copied into one.
