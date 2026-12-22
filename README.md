# Carmack Engineering Ethos

A primary-source-grounded engineering ethos distilled from John Carmack's public works — his daily `.plan` files (1996–2010), *Inlined Code* (2007 + 2014 addendum), *Static Code Analysis* (2011), *Functional Programming in C++* (2012), *Latency Mitigation Strategies* (2013), QuakeCon keynotes, Armadillo Aerospace logs, Lex Fridman #309, and his 2022 Meta departure memo.

Packaged for **direct replication across AI coding agents** (Antigravity, Claude Code, Codex, Cursor, and custom subagents) without motivational fluff or context bloat.

## Repository Layout

```text
carmack-ethos/
├── README.md                              # Overview & installation
├── AGENTS.md                              # Drop-in repo rule (works as AGENTS.md / GEMINI.md / CLAUDE.md)
├── skills/
│   └── carmack-ethos/
│       ├── SKILL.md                       # Progressive-disclosure agent skill (~80 lines)
│       └── references/
│           └── canon.md                   # Primary-source canon with dates & verified quotes
└── LICENSE                                # MIT
```

## Quick Install for Agents

### 1. Install as an Agent Skill (Recommended — Progressive Disclosure)
```bash
npx skills add nebanche/carmack-ethos
```
Or copy `skills/carmack-ethos/` directly into your global skills directory:
- **Antigravity:** `~/.gemini/config/skills/carmack-ethos/`
- **Project-local:** `.agents/skills/carmack-ethos/`

Only the compact `SKILL.md` is loaded when invoked; `references/canon.md` stays out of context until explicitly requested.

### 2. Use as a Repo-Level Rule (`AGENTS.md` / `GEMINI.md` / `CLAUDE.md`)
Copy [`AGENTS.md`](./AGENTS.md) into the root of any repository (or rename to `GEMINI.md` / `CLAUDE.md` depending on your agent).

### 3. Inject into Subagents
Paste the contents of [`AGENTS.md`](./AGENTS.md) directly into a subagent's system prompt or worker brief.

## What's Inside

1. **Core Axioms** — Reality over theory, focus as subtraction, state as the enemy, mechanical verification (`-Werror`), fast feedback loops, killing broken primitives early, end-to-end measurement, and building up rather than down.
2. **Code & Architecture Rules** — Prefer plain functions over speculative classes/frameworks, inline stateful choreography while extracting pure functions, default to immutability, rewrite code when static analyzers complain, assert invariants loudly, and favor incremental refactors.
3. **Execution & Debugging Protocol** — Shortest verification loop first, read primary sources, deterministic repros, live execution inspection ("step a frame"), empirical tie-breaking, and adversarial self-review.
4. **Visible Work Ledger (`.plan` Discipline)** — Plain factual progress tracking (`*` done, `-` open defect/debt, `+` resolved deferred item).
5. **Anti-Patterns** — T1 bias, cosmetic decomposition, warning blindness, architecture astronautics, sunk-cost retrofitting, and intrusive/distorted benchmarking.

For the full primary sources, dates, and verified quotes behind every rule, see [`skills/carmack-ethos/references/canon.md`](./skills/carmack-ethos/references/canon.md).
