# Progressive Plan

Agent Skills for plan-first coding work: size the task, get explicit approval for each phase, delegate implementation, prove coverage, and commit before calling a phase done.

The skills use the open [Agent Skills](https://agentskills.io) format. Each one is a directory with a `SKILL.md` file, optional `references/`, and optional `scripts/`. The same files work in Pi, Claude Code, Codex, Cursor, and any other agent that reads Agent Skills.

## Skills

| Skill | Use it when |
|---|---|
| `progressive-plan` | Starting from an issue or request, sizing the work, writing a master plan and just-in-time phase plans, approving each phase, and delegating implementation. Supports unattended yolo mode for a whole-plan draft PR. |
| `plan-resume` | Starting a new session against an existing `docs/plans` master and phase plans, or continuing after an interruption. |
| `refine-phase` | The user rejects an unapproved phase plan or asks for changes before approving it. |
| `purge` | Running an ambitious maintenance campaign: deleting dead code, chasing a 100x speedup, converting fixed bugs into property tests, proving invariants, or a surgical clean-code pass. Human-invoked only with `/skill:purge <mission>`. |

`plan-resume` and `refine-phase` expect `progressive-plan` to be installed next to them. `purge` is independent and human-invoked.

## Workflow

```mermaid
flowchart TD
    classDef skill fill:#eef6ff,stroke:#4a90d9,stroke-width:2px
    classDef gate fill:#fff7e6,stroke:#d99a2b,stroke-width:2px
    classDef artifact fill:#f5f5f5,stroke:#999

    Request([Issue, request, or interrupted session]) --> Existing{Existing plan?}
    Existing -->|No| Intake["progressive-plan<br/>intake, size, write master"]
    Existing -->|Yes| Resume["plan-resume<br/>reconstruct state from plans and git"]

    Intake --> Master[("master.md<br/>objective, goal flow, definition of done, phase map")]
    Master -->|add-phase / write-plan| Phase[("phase plan<br/>end-to-end S1, steps, acceptance, verification")]
    Resume -->|current phase| Phase

    Phase --> Check{"check<br/>content and coverage?"}
    Check -->|No: fix plan| Phase
    Check -->|Yes| Approve{User explicitly<br/>approves the phase?}
    Approve -->|No| Refine["refine-phase<br/>revise and re-present"]
    Refine --> Check
    Approve -->|Yes| Implement["Delegate the phase to a subagent<br/>implement, verify, write closeout"]

    Implement --> Review["Coordinator reviews evidence<br/>scope and standards checks"]
    Review --> Record["record-commit --by worker"]
    Record --> Close{"close<br/>coverage, standards, commit?"}
    Close -->|No: return to review| Review
    Close -->|Yes| More{Master definition<br/>of done met?}
    More -->|No: next phase plan| Phase
    More -->|Yes| Finish(["report; draft PR; keep or remove plan files"])

    class Intake,Resume,Refine,Implement skill
    class Check,Approve,Close,More gate
    class Master,Phase artifact
```

`progressive-plan` owns the loop: intake, sizing, the master plan, just-in-time phase plans, the approval gate, delegation, closeout, and the commit gate. `refine-phase` handles a rejected phase plan and returns it to the approval gate. `plan-resume` re-enters the loop for an existing plan by reconstructing state from `master.md`, the phase plan, and git history. Implementation does not start until the user explicitly approves the current phase, unless the master records yolo mode. Each generated `master.md` also carries a `Goal flow` section: a small Mermaid diagram of the user-visible outcome for the person approving phases. Existing masters are upgraded by `plan-resume` before it continues. Each master records the project's real format, lint, type-check, and test commands, and a phase cannot be `done` while its code standards check is open.

When a plan is ready for review, the skill asks whether to open a draft PR so the user can read it on GitHub. If one is open, the skill pushes at phase boundaries: a plan before its approval request, and the phase commit with its closeout metadata when the phase closes. When the master plan is complete, it asks whether to keep the plan files or remove them from the PR. Keeping them archives the plan under `docs/plans/archive/<slug>/`, so a new master plan can use the active path again; removing them leaves only the product changes in the PR. Before review starts, the condense gate rebuilds the branch as one commit per phase and verifies the product tree is unchanged. After that decision, the skill updates the PR title to a conventional-commit title (`feat:`, `fix:`, and so on) and applies a brief PR body: a summary diagram and diff sketch, before/after evidence, and a merge-danger note. `pr-body` generates the draft from the plan and git history.

`add-phase --outline` adds a `planned` row without a plan; `write-plan` creates the plan just in time. `approve` validates the plan content before recording approval. It refuses a plan that still contains template placeholders, has no steps or acceptance criteria, omits an affecting discovery, or does not name its end-to-end path at S1. Every phase is a vertical slice, a tracer bullet: S1 is the thinnest end-to-end path through the layers the phase touches, and later steps widen or deepen it. A pure refactor or migration records `none` with the reason and what proves the behavior is unchanged. After review, `record-commit` records the phase commit and implementer, and `close` is the only transition that marks a phase done. `close` requires an `addressed` closeout, a `met` row for every criterion and claimed definition-of-done item, a checked code-standards list, an implementer, and a real commit. `check --strict` turns warnings into errors for CI.

`new --size small` uses compact master and phase templates. All sizes keep the same required sections and gates.

Each plan also gets `progress.md`, a generated one-page view for humans: current status, one line per phase, the next action, proof, decisions, and links. The lifecycle commands refresh it automatically; run `digest <plan-dir>` to regenerate it by hand or `digest <plan-dir> --stdout` to print it. `master.md` and the phase plans stay complete for the implementing agent.

## Yolo mode

Yolo mode implements a whole master plan unattended and returns a draft PR for a human to review. The user authorizes it once, at plan creation:

```bash
python3 skills/progressive-plan/scripts/progressive_plan.py new "Overnight import work" \
  --mode yolo --authorized-by "Jorge"
```

The master records `Mode: yolo` and `Mode authorized by: <user>, <date>`. `check` refuses a yolo master without that authorization, and `approve --yolo` refuses a master that is not in yolo mode. Each phase is still planned, checked, delegated to one worker, reviewed, closed out, and committed. The difference is that phase approval uses the master authorization instead of waiting for the user:

```bash
python3 skills/progressive-plan/scripts/progressive_plan.py approve docs/plans/<slug> P1 --by "Jorge" --yolo
```

The coordinator opens the draft PR before implementation and pushes at phase boundaries. At the end it condenses the draft branch to one commit per phase, archives the plan files, updates the PR title and applies the brief `pr-body` draft, and leaves the PR as a draft. It never merges, deploys, releases, or marks the PR ready. It stops and reports on a blocked phase, a scope or contract change, a product decision, failing verification that cannot be fixed honestly, a repeated worker failure, missing credentials, or an exhausted budget.

## Commands

```bash
# Scaffold
python3 skills/progressive-plan/scripts/progressive_plan.py new "<Title>" --root docs/plans --size small
python3 skills/progressive-plan/scripts/progressive_plan.py new "<Title>" --mode yolo --authorized-by "Jorge"
python3 skills/progressive-plan/scripts/progressive_plan.py add-phase docs/plans/<slug> "<Phase>" --depends none --outline
python3 skills/progressive-plan/scripts/progressive_plan.py write-plan docs/plans/<slug> P1

# Approve and implement
python3 skills/progressive-plan/scripts/progressive_plan.py approve docs/plans/<slug> P1 --by "<user>"
python3 skills/progressive-plan/scripts/progressive_plan.py approve docs/plans/<slug> P1 --by "<user>" --yolo
python3 skills/progressive-plan/scripts/progressive_plan.py reopen docs/plans/<slug> P1

# Record and close
python3 skills/progressive-plan/scripts/progressive_plan.py record-commit docs/plans/<slug> P1 --by <worker>
python3 skills/progressive-plan/scripts/progressive_plan.py close docs/plans/<slug> P1 --by <worker>

# Track and validate
python3 skills/progressive-plan/scripts/progressive_plan.py add-discovery docs/plans/<slug> P1 "<text>" --affects P1 --type note --action "<text>"
python3 skills/progressive-plan/scripts/progressive_plan.py add-decision docs/plans/<slug> "<text>" --reason "<why>"
python3 skills/progressive-plan/scripts/progressive_plan.py discoveries docs/plans/<slug> P1
python3 skills/progressive-plan/scripts/progressive_plan.py scope docs/plans/<slug> P1
python3 skills/progressive-plan/scripts/progressive_plan.py report docs/plans/<slug>
python3 skills/progressive-plan/scripts/progressive_plan.py pr-body docs/plans/<slug> --door two-way --blast-radius contained
python3 skills/progressive-plan/scripts/progressive_plan.py archive docs/plans/<slug>
python3 skills/progressive-plan/scripts/progressive_plan.py condense docs/plans/<slug> --plans keep
python3 skills/progressive-plan/scripts/progressive_plan.py check docs/plans/<slug> --strict
python3 skills/progressive-plan/scripts/progressive_plan.py status docs/plans/<slug> --json
```

## Layout

```
skills/
├── progressive-plan/
│   ├── SKILL.md
│   ├── references/        # templates, gates, standards, closeout, examples
│   └── scripts/
│       ├── progressive_plan.py
│       └── planlib.py     # shared parser, validation, status, report
├── plan-resume/
│   ├── SKILL.md
│   ├── references/
│   └── scripts/
└── refine-phase/
    ├── SKILL.md
    └── references/
tests/
└── test_*.py
```

`skills/` is the canonical location. The repository also links that directory into the agent-specific paths so an agent opened at the repository root finds the skills without an install step:

- `.agents/skills` → `../skills` (Pi, Codex, Cursor, Zed, and other agents)
- `.claude/skills` → `../skills` (Claude Code)
- `.prime/agent/skills` → `../../skills` (prime-agent)

## Install

Use the [Skills CLI](https://skills.sh) to install from this repository into any supported agent:

```bash
# Install into the current project
npx skills add jorgepvenegas/progressive-plan

# Install for every project
npx skills add jorgepvenegas/progressive-plan -g

# Install one skill for one agent
npx skills add jorgepvenegas/progressive-plan --skill progressive-plan -a claude-code -g
```

The CLI detects installed agents. Common agent names are `claude-code` and `pi`. Skills are installed to `.agents/skills/` for Pi and to `.claude/skills/` for Claude Code. Use `-g` for the user-level directories (`~/.agents/skills/` or `~/.claude/skills/`).

Check discovery without installing:

```bash
npx skills add jorgepvenegas/progressive-plan --list
```

Update installed copies with `npx skills update` or by re-running the install command. A copy-based install does not track the repository automatically.

### Manual install

Copy or link each directory under `skills/` into the agent's skills directory:

| Agent | Project path | User path |
|---|---|---|
| Pi, Codex, Cursor, Zed | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| prime-agent | `.prime/agent/skills/` | `~/.prime/agent/skills/` |

Keep the directory names unchanged. The Agent Skills specification requires `name` to match the parent directory.

## Development

The scripts use only the Python standard library. Run the tests from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

The tests scaffold plans in temporary directories and exercise approval, outline phases, malformed rows, dependency cycles, discovery propagation, closeout coverage, commit recording, history condensation, branch reconciliation, and scope checks.

CI runs the same command on every push and pull request.

## Portability

The skill instructions are harness-neutral. They refer to files relative to the skill directory and describe delegation by capability rather than by one product's API:

- prime-agent: `rlm.spawn` and `agent_message`
- Claude Code: the Task tool
- Pi: the `pi-subagents` tools

Scripts need only Python 3. Run them from the repository root as shown in each skill, and replace `<skill-dir>` with the absolute path to the installed skill.
