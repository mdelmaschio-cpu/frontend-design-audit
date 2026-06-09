# CLAUDE.md — frontend-design-audit

## What This Repository Is

This is a **Claude Code skill/plugin** — not a traditional application. It defines a reusable `frontend-design-audit` skill that Claude can invoke to evaluate and improve front-end UI code against 15 established usability principles. There is no build step, no test suite, and no runtime — the "code" is structured instruction files and reference material.

## Repository Layout

```
frontend-design-audit/
├── .claude/
│   ├── commands/                     # Sub-command entry points (evaluated top-to-bottom)
│   │   ├── evaluate.md               # Audit-only mode — no implementation
│   │   ├── improve.md                # Implementation mode — uses a prior audit
│   │   └── quick.md                  # Auto-fix mode — evaluate + implement in one pass
│   └── skills/
│       └── frontend-design-audit/
│           └── SKILL.md              # Core skill definition (420 lines) — the primary source of truth
├── .claude-plugin/
│   ├── plugin.json                   # Plugin manifest (name, version, author, entry points)
│   └── marketplace.json              # Marketplace listing metadata
├── examples/
│   ├── coffee-shop.html / coffee-shop-improved.html
│   ├── saas-pricing.html / saas-pricing-improved.html
│   ├── task-dashboard.html / task-dashboard-improved.html
│   ├── reports/                      # Audit reports for each example pair
│   └── screenshots/                  # Before/after PNG screenshots
├── references/
│   ├── heuristics.md                 # 15-principle reference — what to look for, violation patterns (737 lines)
│   └── patterns.md                   # Code fix examples — CSS tokens, ARIA, interactions (1003 lines)
├── README.md                         # User-facing install and usage documentation
└── LICENSE                           # MIT
```

## Core Files — Where to Focus

| File | Purpose | When to edit |
|------|---------|--------------|
| `.claude/skills/frontend-design-audit/SKILL.md` | Full audit workflow, severity scale, implementation phases, communication guidelines | Changing skill behavior or evaluation process |
| `references/heuristics.md` | Per-principle definitions, violation patterns, what to look for in code | Adding/refining a principle or its violation patterns |
| `references/patterns.md` | Concrete code fixes (CSS tokens, ARIA, interactions, visual design) | Adding new fix patterns or code examples |
| `.claude/commands/*.md` | Command entry points that reference SKILL.md and references | Changing how a specific mode is triggered or scoped |
| `.claude-plugin/plugin.json` | Plugin manifest — version, name, author, entry points | Releasing a new version or changing metadata |

## The Skill's Workflow

The skill operates in two input modes:
- **Local project** — reads source files, evaluates, then implements fixes
- **Live URL** — fetches HTML via WebFetch, reports only (no code changes)

The default workflow has six steps:
1. **Discover** — Read all UI files (Glob → Read) or fetch the URL
2. **Evaluate** — Systematically check all 15 principles; read `references/heuristics.md` during this step
3. **Report** — Structured findings grouped by severity (4 → 1), with strengths section
4. **Discuss** — Walk the user through findings; let them skip any
5. **Implement** — Three phases: (1) establish CSS design tokens, (2) apply fixes through the token system, (3) design coherence pass. Read `references/patterns.md` during this step.
6. **Verify** — Re-read modified files for fix-introduced issues (semantic-visual sync, specificity conflicts, token leaks)

The three sub-commands modify this workflow:
- `:evaluate` — stops after Step 3, no implementation
- `:improve` — starts at Step 5, assumes a prior audit exists
- `:quick` — runs Steps 1–3 silently, auto-implements severity 3–4 findings without discussion

## The 15 Usability Principles

| # | Principle |
|---|-----------|
| 1 | Visibility of System Status |
| 2 | Match Between System and Real World |
| 3 | User Control and Freedom |
| 4 | Consistency and Standards |
| 5 | Error Prevention |
| 6 | Recognition Over Recall |
| 7 | Flexibility and Efficiency |
| 8 | Aesthetic and Minimalist Design |
| 9 | Error Recovery |
| 10 | Help and Documentation |
| 11 | Affordances and Signifiers |
| 12 | Structure |
| 13 | Accessibility |
| 14 | Perceptibility |
| 15 | Tolerance and Forgiveness |

Full definitions and code-level violation patterns for each are in `references/heuristics.md`.

## Severity Scale

| Rating | Label | Meaning |
|--------|-------|---------|
| 4 | Catastrophe | Users cannot complete tasks or make serious errors |
| 3 | Major | Users struggle significantly |
| 2 | Minor | Users notice but work around it |
| 1 | Cosmetic | Aesthetic issue only |
| 0 | Not a problem | No usability issue |

Rate severity by **user impact** (frequency × impact × persistence), never by implementation difficulty.

## How the Plugin System Works

This plugin is distributed through the Claude Code marketplace. The entry points are:

```json
// .claude-plugin/plugin.json
{
  "commands": "./.claude/commands",
  "skills": "./.claude/skills"
}
```

Command files (`.claude/commands/*.md`) are the user-facing entry points. Each one instructs Claude to read SKILL.md and the appropriate reference files before acting. The skill definition in SKILL.md is the authoritative source — commands are thin wrappers.

## Development Conventions

**No build process.** All files are plain Markdown and JSON. Changes take effect immediately.

**Reference file loading is progressive** — `heuristics.md` is read during evaluation (Steps 1–3 only), `patterns.md` is read during implementation (Step 5 only). Don't instruct the skill to load both upfront — it wastes tokens on evaluate-only runs.

**Examples are living documentation.** The `examples/` directory contains three complete before/after pairs with audit reports. When refining the skill, verify the output still matches the quality shown in `examples/reports/`. These are the ground truth for what good output looks like.

**Principle numbering is fixed.** The 15 principles are numbered 1–15 in a specific order across SKILL.md, heuristics.md, patterns.md, and the examples. Don't renumber or reorder them — existing reports and examples reference them by number.

**Severity ratings must be consistent.** The 0–4 scale is used identically in SKILL.md, command files, examples, and any generated reports. If you refine rating guidance, update all locations.

## Making Changes

**Adding a new violation pattern to a principle:**
Edit `references/heuristics.md` under the relevant principle section. Follow the existing format: what to search for in code, what the violation looks like, and what a fix achieves.

**Adding a new fix pattern:**
Edit `references/patterns.md`. Group by category (loading states, accessibility, visual design, etc.). Always provide complete, copy-pasteable code — no pseudocode.

**Changing the audit workflow:**
Edit `.claude/skills/frontend-design-audit/SKILL.md`. This is the canonical workflow definition. The command files delegate to it.

**Changing a command's scope or behavior:**
Edit the relevant file in `.claude/commands/`. These are short — keep them as thin wrappers around SKILL.md rather than duplicating logic.

**Releasing a new version:**
Bump `"version"` in `.claude-plugin/plugin.json`. Follow semver: patch for fixes to instruction quality, minor for new patterns or principles, major for workflow restructuring.

## Installation (for reference)

```bash
# Marketplace (recommended — one-time, works across all projects)
/plugin marketplace add mistyhx/frontend-design-audit
/plugin menu   # select and install from the list

# Direct load (per-session)
claude --plugin-dir ~/plugins/frontend-design-audit
```

## What This Skill Does NOT Do

- Build new interfaces from scratch
- Optimize performance (Lighthouse scores, bundle size, etc.)
- Security auditing
- Backend logic review
- Fix bugs (usability-only, not correctness)

When a request falls outside this scope, say so and suggest the appropriate tool or approach.
