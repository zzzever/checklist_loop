# Checklist-Loop — Claude Code Skill

Checklist-driven multi-agent + human collaboration loop for Claude Code. Five specialized subagents (A/B/C/D/E) under Master orchestration ensure every code change goes through Execute → Review → Test → User Confirm before it's "done."

## Overview

When you run `/checklist-loop <task>`, the Master agent:

1. **Analyzes** the task → builds a quantified checklist (5-10 items)
2. **Dispatches** specialized agents in a structured pipeline:
   - **A** (Executor) — implements fixes, the only agent that modifies files
   - **B** (Reviewer) — reviews A's diff, has veto power
   - **C** (Func/Perf Tester) — code trace, unit tests, performance profiling
   - **D** (Integration/E2E Tester) — cross-module contracts, API validation
   - **E** (UI/Build Tester) — visual correctness, build health, a11y
3. **Merges** verdicts, updates the checklist, detects trend signals
4. **Presents** a summary to you for review — you mark FAIL items
5. **Re-executes** only failed items in subsequent rounds (max 3)
6. **Final decision** — you choose: defer, accept, or continue

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed and configured

### Setup

```bash
# Clone the repo
git clone https://github.com/<your-username>/checklist-loop.git

# Copy the skill into your project's Claude skills directory
cp checklist-loop/skills/checklist-loop.md <your-project>/.claude/skills/
```

Or for a single project:

```bash
# Download directly
curl -o .claude/skills/checklist-loop.md https://raw.githubusercontent.com/<your-username>/checklist-loop/main/skills/checklist-loop.md
```

Verify installation:

```bash
ls .claude/skills/checklist-loop.md   # should exist
```

## Usage

```
/checklist-loop <task description>
```

### Example

```
/checklist-loop Fix intraday chart tick labels not showing in the stock chart component
```

### Walkthrough

**Round 0 — Analysis:** Master scans the codebase, traces the data flow, identifies edge cases, and presents you with a checklist:

```
| # | Cat  | Item                              | Metric                                    |
|---|------|-----------------------------------|-------------------------------------------|
| 1 | FUNC | Tick labels visible               | 10 labels from 09:30 to 15:00 all rendered |
| 2 | PERF | Chart render < 100ms              | render time measured via React Profiler    |
| 3 | UI   | Labels readable on mobile         | font-size >= 10px at 375px viewport        |
| ...                                                                    |
```

You review → approve → Round 1 begins.

**Round 1 — Full Execution:** A writes code → B reviews it → C, D, E verify in parallel → Master shows results:

```
| # | Cat  | Item                  | Status | Evidence                          |
|---|------|-----------------------|--------|-----------------------------------|
| 1 | FUNC | Tick labels visible   | ✅ PASS | tickMarkFormatter: HH:MM compare  |
| 2 | PERF | Chart render < 100ms  | ✅ PASS | memoization added, 45ms avg       |
| 3 | UI   | Labels on mobile      | ❌ FAIL | font-size: 8px below threshold    |
```

**Round 2 — Partial Re-exec:** Only item 3 goes through A+B repair → C/D/E re-verify all items (catch regressions) → you confirm.

**Round 3 — Done:** All PASS, task complete.

## Architecture

```
Round 1:   A ──→ B ──→ C ∥ D ∥ E ──→ Master ──→ User
Round 2+:  A ──→ B ──→ C ∥ D ∥ E ──→ Master ──→ User   (A+B: FAIL items only)
```

### Agent Roles

| Agent | Role | Write FS? | Timeout |
|-------|------|-----------|---------|
| Master | Orchestrator: parse, checklist, dispatch, merge, present | checklist.json + summary.json | — |
| A | Executor: implements fixes | modified files | 5 min |
| B | Reviewer: reviews diff, veto power | read-only | 3 min |
| C | Func + Perf tester | read-only | 3 min |
| D | Integration + E2E tester | read-only | 3 min |
| E | UI + Build tester | read-only | 3 min |

### Artifacts

Each task creates a timestamped directory under `.claude/artifacts/<slug>/`:

```
.claude/artifacts/<slug>/
  checklist.json          ← single source of truth
  summary.json            ← per-round user-facing report
  r1/{A,B,C,D,E}.json     ← Round 1 agent outputs
  r2/{A,B,C,D,E}.json     ← Round 2 agent outputs
```

### Checklist Categories

| Category | Scope |
|----------|-------|
| FUNC | Functional correctness |
| PERF | Performance, latency, memory |
| RELI | Error handling, edge cases, concurrency |
| UI | Visual rendering, responsive, a11y |
| BUILD | Compilation, bundling, type-checking |

### Trend Signals

The Master detects and reports early-warning signals across rounds:

| Signal | Meaning |
|--------|---------|
| `escalating:<id>` | Same item fails repeatedly |
| `rising_fail_count` | Regression introduced |
| `stalled` | No progress this round |
| `scope_creep` | Task expanding beyond original scope |
| `build_broken` | Build regressed |

## Key Design Principles

1. **Human in the loop** — You review and approve after every round; no autonomous "auto-fix"
2. **Adversarial verification** — A writes, B reviews (has veto), C/D/E independently test — no self-review
3. **Partial re-execution** — Rounds 2+ only repair FAIL items, not full reruns
4. **Quantified metrics** — Every checklist item has a measurable pass/fail criterion
5. **Max 3 rounds** — Prevents infinite loops; after Round 3, you decide (defer/accept/continue)

## File Structure

```
checklist-loop/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── checklist-loop.md    ← the skill definition
```

## Contributing

Issues and PRs welcome. The skill is versioned (v11 as of this release) — propose changes by editing `skills/checklist-loop.md` and incrementing the version header.

## License

MIT © 2026 gaoyantao
