---
name: icm-project
description: "Create and operate Interpretable Context Methodology (ICM) project instances from the NathanForster/ICM template library. Use when asked to 'ICM this', 'set up an ICM project', 'create an ICM workspace', 'scaffold an agent-structured project repo', 'add stage-gated pipeline + human review gates', 'set up requirements register and validation briefs', 'set up a DEMO with CLAUDE.md proxy and icm-reviewer sub-agent', or to run .icm-runner.py / check_requirements.py. Not for the RinDig/icm-architect workspace-design skill (that is /agentarchitect)."
---

# ICM Project (RIG layer over NathanForster/ICM)

Upstream ICM is a **templates library**, not an agent skill. It ships three project
templates plus an optional overlay, and a set of instructions an AI agent follows to
generate a project instance. This layer turns that library into a callable skill for
Aside, Antigravity, and any agent that reads `SKILL.md`.

Upstream's method and templates are untouched. Only `rig/` is RIG-owned, so upstream
merges stay clean.

- Fork: `https://github.com/mrodgersjs-web/ICM` (fork of `NathanForster/ICM`, MIT)
- Upstream pinned: `aa2b0c7` (2026-12-16)
- Templates live in the repo root: `Templates/`, `Examples/`

## What ICM is

Folder structure as the workflow engine. An agent orchestrates by **reading files**, not
by running a framework. Every routing decision, context boundary and workflow stage is a
readable file.

Five ideas hold it together: **interpretability** (no hidden runtime state),
**context isolation** (a workspace loads only its own context), **deterministic
routing** (the same task always routes to the same workspace), **explicit ownership**
(each workspace owns its workflows, outputs, state and standards), and **persistent
memory** (decisions and state are files that survive sessions).

Three core files describe every workspace:

| File | What it carries |
|------|-----------------|
| `ICM.md` | Purpose, what to load, when to escalate, project-wide constraints |
| `CONTEXT.md` | The routing map, allowed and forbidden actions, workflow stages |
| `AGENT.md` | Inputs, outputs, Definition of Done, escalation triggers |

## Pick the template first

| Template | Use it when |
|----------|-------------|
| `generic-agent-oriented-ICM/` | General work: content, software, business operations, documentation. Starts with three workspaces: `writing-room/`, `production/`, `community/` |
| `systems-engineering-ICM/` | Engineering-heavy and governance-heavy work: automation, DAQ, hardware/software integration, requirements, standards, risk management, compliance, V&V, decision logs |
| `demo-simple/` | A one-minute live demo. At most four questions, then a small project with a requirements register, backlog, implementation and validation briefs, and a handoff. **Not** for real projects |
| `advanced-options/` | An **overlay**, not a base. Merged onto one of the two base templates when the project needs enforced human review gates and per-requirement implementation/validation artifacts |

`demo-simple/` replaces the full interview entirely: when it is chosen, follow
`Templates/demo-simple/SETUP.md` from its Step 1 and ignore everything else.

## Mode A: create a project instance

This is the main mode.

**Step 1 — Ask which template.** Offer the three options above. If `demo-simple` is
picked, switch to Mode B and stop following this mode.

**Step 2 — Ask whether the advanced overlay is wanted.** Explain what it adds before
the answer, so the choice is informed:

- a stage-gated pipeline runner (`.icm-runner.py`, `run_data_pipeline.sh`,
  `run_source_dev.sh`) with human review pauses between stages
- an independent sub-agent (`.claude/agents/icm-reviewer.md`) that reviews each
  requirement's brief before coding and its evidence before commit, with no API key
- a `CLAUDE.md` context proxy enforcing a mandatory implementation → validation
  sequence per requirement
- stricter global constraints (`ICM.md`) covering output formatting, code standards and
  hallucination guardrails

**Step 3 — Generate.** Follow `Templates/AI_PROJECT_CREATION_INSTRUCTIONS.md` in the
fork, from its Step 1. That file is authoritative on the interview, the merge rules and
the generation rules. Read it in full; do not work from memory of it.

Key rules it carries:

- The overlay is **additive**. The base template stays authoritative for structure.
- Root `ICM.md`: keep the base file, append the overlay's four sections as
  "Part B — Pipeline execution constraints".
- Root `CONTEXT.md`: keep the base routing tables, deliverable library and version
  control sections. **Discard** the overlay's §5 (routing) and §6 (version control) —
  their rows are examples that may name folders the project does not have. Merge the
  overlay's §1–4 in as a "Pipeline blueprint" part with the project's real stage names.
- `.claude/agents/icm-reviewer.md`: copy to the same path, adjust its register path and
  Limits, and make sure `.gitignore` does not exclude `.claude/agents/`.
- Scripts at the instance root get **one combined row** in the Non-workspace table
  ("pipeline runner + config — not routed; invoked by workspaces"), not a row each.
- Stage folders live under the owning workspace (`<workspace>/workflows/0N-<stage>/`),
  never loose at the root.
- Target folder is `<parent folder of the ICM repository>/<PROJECT>/`. With the
  recommended layout that is `.ai/<PROJECT>/`. If the target exists and is not empty,
  stop and ask.
- Review the generated `.gitignore` **before the first commit**. Anything committed once
  stays in the history even after it is later ignored.

**Step 4 — Verify.** The upstream done-test is exact:

1. The target folder contains no `{{` placeholders: `grep -rn "{{" <target>` returns
   nothing.
2. Every workspace folder named in the root `CONTEXT.md` routing tables exists.
3. Every workspace has `ICM.md`, `CONTEXT.md` and `AGENT.md`.
4. `python3 Templates/advanced-options/check_requirements.py --register <target>/requirements/requirements-register.md`
   exits 0 with no orphan artifacts and no register rows missing ICM artifacts.

Report the absolute target path and the read-back of each check.

## Mode B: demo-simple

For a live demonstration or a first look. Follow `Templates/demo-simple/SETUP.md` from
its Step 1.

- At most **four** questions, and every question has a default. Q1 project, Q2 purpose,
  Q3 language, Q4 features. If the operator picks an example project, Q2 and Q4 are
  answered by the example and only Q3 is asked.
- Use the example projects listed in `Templates/demo-simple/README.md` § *Example
  projects*: `demo-unit-converter` (default, safest), `demo-sensor-stats` (engineering
  audiences), `demo-roman-numerals` (many edge cases), `demo-password-checker`
  (security-minded), `demo-bill-splitter` (non-technical).
- Copy `Templates/demo-simple/project/` to the target, then replace every placeholder.
  The placeholders are: `{{PROJECT}}`, `{{PROJECT_PATH}}`, `{{PURPOSE}}`, `{{STACK}}`,
  `{{STACK_GITIGNORE}}`, `{{TEST_COMMAND}}`, `{{STANDARDS}}`, `{{DATE}}`,
  `{{ICM_COMMIT}}`, `{{FUNCTIONAL_REQUIREMENTS}}`, `{{REQ_SUMMARY}}`,
  `{{NEXT_REQ_ID}}`, `{{BACKLOG_ROWS}}`, `{{NF_REQUIREMENT}}`.
- Check the toolchain for the chosen language. If it is missing, finish the setup anyway
  and say so in the hand-over.
- Do **not** run `git init` or commit.
- Avoid PowerShell where `Get-ExecutionPolicy` returns `Restricted`: the Pester tests
  will not run.

## Mode C: operate a running instance

Once a project exists, the loop is:

```
requirement ─► implementation brief ─► human approval ─► code + tests
            ─► validation brief ─► Verified ─► handoff updated
```

Read `state/HANDOFF.md` at the start of every session and update it at the end. Route
by the root `CONTEXT.md` table; when no row matches, stop and ask rather than guessing.

### The runner

```bash
# Full context assembly + one stage (calls an LLM API)
python3 .icm-runner.py <workspace_root> <stage_folder_name> \
    --input <brief> [--artifact <previous_stage_output>]

# No API call: validate a review that is already saved
python3 .icm-runner.py <workspace_root> <stage_folder_name> --input <brief> --check
```

The runner assembles context by walking up from the stage folder to the **topmost**
ancestor holding `ICM.md` (the project root, bounded by the repo's `.git`), loading root
`ICM.md`/`CONTEXT.md` (Layers 0/1), any intermediate workspace `ICM.md`/`CONTEXT.md`
(Layer 1a) and the stage `CONTEXT.md` (Layer 2). `--input` restricts Layer 4 to one
brief; `--artifact` adds e.g. the previous stage's output.

It exits 1, leaving any earlier output file unchanged, when the stage has no contract or
the reply is empty, refused, cut off, or missing a section the contract's
`## Output Schema` lists.

### The consistency checker

```bash
python3 check_requirements.py \
    --register <path>/requirements-register.md \
    --impl-dir <path>/03-implementation \
    --val-dir <path>/04-validation
```

Flags register rows missing ICM artifacts and orphan artifacts.

### The reviewer sub-agent

`.claude/agents/icm-reviewer.md` is the independent reviewer for stages 03 and 04. It
runs on the session's own model and needs no API key. In a tool without sub-agents, give
the file to a separate new session.

Its discipline is the point: it is told a stage and a brief's file name, it did not write
the brief or the code, and if it is also handed someone else's opinion or a suggested
verdict, it disregards it and reaches its own.

## Formal deliverables

DoD Data Item Description digests (SRS, SDD, STP, RTVM, cybersecurity test documents),
manual templates and UAT artifacts live in the companion **SE-Deliverables** repo
(`https://github.com/NathanForster/SE-Deliverables`, MIT, pinned `73724bc`). It is
optional and independent of the advanced overlay: any ICM project with formal
deliverable requirements can reference it.

Two rules: it is cloned **beside** the project under the parent `.ai/` folder
(`.ai/SE-Deliverables/`), and the library is **never copied into** a project. Project
instances generate their own deliverables in their own `docs/` folder.

## RIG invariants this layer adds

1. Upstream stays untouched. Only `rig/` is RIG-owned.
2. The template choice is made before any file is generated, and the answer is recorded.
3. The upstream done-test runs before "done" is claimed: no `{{` left, every routed
   workspace exists, every workspace has all three core files, `check_requirements.py`
   exits 0.
4. A generated instance goes in **its own repository**, never inside the templates repo.
5. The `.gitignore` is reviewed before the first commit. Credentials never enter the
   history.
6. Requirement traceability holds: no code without a `Baselined` requirement row, through
   an implementation brief and a validation brief.
7. Nothing outward without Mike's approval of the exact text.

## RIG gates

- **Gate-D.** Any outward action — publish, push, deploy, send, paid call — stays
  `DRAFT_ONLY_AWAITING_MIKE` with `send_executed=false`. Creating a local project folder
  is internal and needs no gate; committing or pushing needs Mike's word.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never self-certified.
- **No secrets in the repo.** Keychain names only; never print or store raw keys.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  check output, taken through a different path than the one that did the work.

## RIG traps

- `demo-simple` is not a real-project starting point. Using it for real work is the
  single most common misuse.
- The overlay's `CONTEXT.md` §5 and §6 are examples. Copying them over the base file
  breaks routing for folders the project does not have.
- `.icm-runner.py` is a dotfile. A naive glob or copy of the templates misses it.
- The runner's `--check` path needs no API key; without `--check` it needs one. Passing
  a brief without `--input` pulls in every file whose name contains `input` or
  `artifact`, which is usually more context than intended.
- `check_requirements.py` defaults point at the sys-eng layout. On a generic or demo
  instance the paths must be passed explicitly.
- The `.gitignore` sequence is `.gitignore` **first**, then the first commit. The
  reverse leaves credentials in history permanently.

## Files

| Path | What it is |
|------|------------|
| `Templates/AI_PROJECT_CREATION_INSTRUCTIONS.md` | The authoritative creation interview and merge rules. Read in full before generating |
| `Templates/generic-agent-oriented-ICM/` | General-purpose template |
| `Templates/systems-engineering-ICM/` | Engineering and governance template |
| `Templates/demo-simple/` | One-minute demo template. `SETUP.md` is the entry point |
| `Templates/advanced-options/` | Optional overlay: runner, reviewer, `CLAUDE.md` |
| `Examples/` | Worked instances showing what a generated project looks like |
| `Interpretable_Context_Methodology_(ICM).pdf` / `.pptx` | Full methodology walkthrough |

## Terms

- **ICM** — Interpretable Context Methodology. Folder structure as agent architecture.
- **Workspace** — a routed unit of work with its own `ICM.md`, `CONTEXT.md`, `AGENT.md`.
- **Stage** — one numbered step inside a workspace, `workflows/0N-<stage>/`, with its own
  `CONTEXT.md` acting as a contract.
- **Brief** — the per-requirement artifact a stage consumes.
- **Overlay** — `advanced-options/`, merged onto a base template; additive only.
- **Layer 0/1/1a/2/4** — the runner's context layers: project root, workspace, stage
  contract, brief/artifact.

## Limits

- The templates are usable today; upstream describes the methodology as early-stage, not
  deployed at organisational scale.
- `Templates/advanced-options/.icm-runner.py` needs an LLM API for the non-`--check`
  path. It reads `LLM_PROVIDER` (`anthropic` or `openai`), `LLM_MODEL`, and the matching
  key, loading `src/config/.env` automatically. It constructs the OpenAI client without
  a `base_url` argument, so the OpenAI SDK's `OPENAI_BASE_URL` environment variable is
  the way to point it at RIG's local LiteLLM gateway on `127.0.0.1:18770/v1`. The
  Anthropic path has no equivalent switch.
- The runner exits 1 on a refused or truncated reply. A refusal is not a bug in the
  project; it is a contract the stage did not meet.
- This layer documents and installs the templates. It does not host them; the fork is
  the source of truth for file contents.

## Sources

Every claim above traces to a file in the fork. Paths are relative to the repo root.

- `Templates/AI_PROJECT_CREATION_INSTRUCTIONS.md` — template options, the advanced-overlay
  merge rules, the target-folder rule, the `.gitignore` rule
- `Templates/advanced-options/README.md` — what the overlay adds, the merge table, the
  formal-deliverables rule
- `Templates/demo-simple/README.md` — the example projects, the four questions, the
  presenter run sheet
- `Templates/demo-simple/SETUP.md` — the demo flow, the placeholder table, the toolchain
  table, the "no `{{` left" verification
- `Templates/generic-agent-oriented-ICM/ICM.md` — the six agent instructions and the
  workspace philosophy
- `Templates/generic-agent-oriented-ICM/CONTEXT.md` — the routing-table contract, the
  active/registry split, the Non-workspace table, the deliverable library
- `Templates/generic-agent-oriented-ICM/production/AGENT.md` — the workspace contract
  shape: inputs, outputs, Definition of Done, escalate-when
- `Templates/demo-simple/project/ICM.md` — the project-wide constraints: traceability,
  the operator approval boundary, the escalation list
- `Templates/advanced-options/.claude/agents/icm-reviewer.md` — the independent-reviewer
  discipline
- `Templates/advanced-options/.icm-runner.py` — the runner's CLI, the context layers, the
  exit-1 conditions
- `Templates/advanced-options/check_requirements.py` — the checker CLI and the three
  default paths
- `LICENSE` — MIT, Copyright (c) 2026 Nathan Forster
