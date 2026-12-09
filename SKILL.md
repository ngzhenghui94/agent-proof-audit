---
name: agent-proof-audit
description: Read-only audit of a codebase for how to make it harder for AI agents to introduce mistakes - architecture, static analysis, tests, formal verification, runtime checks, CI feedback loops, agent instructions (CLAUDE.md, skills, prompts) and past bugs - ending in a prioritized roadmap. Use when the user asks to "make this repo agent-proof", "harden the codebase for AI agents", "stop Claude from breaking things", "audit our guardrails", "why do agents keep introducing bugs here", "what checks should we enforce", or runs /agent-proof-audit. Changes no code.
---

# Agent-proof audit

Goal: find where an agent working in this repo can make a mistake that nothing catches quickly, and recommend the cheapest mechanism that would catch it. A mistake caught by the compiler in 2 seconds is worth more than one caught by a reviewer next week.

**Read-only.** Change no code, config, CI or instructions, and commit nothing, until the user has reviewed the findings. This overrides any standing "commit and push" rule: the report is not a code change. Running existing builds, tests, linters and `git log` is fine.

## 1. Scope

- If the working directory holds many unrelated projects, ask which one to audit. Don't audit a whole projects folder.
- Map the repo first: languages, packages/crates/modules, entry points, build system, CI files, test layout, agent instructions (`CLAUDE.md`, `AGENTS.md`, `.claude/`, `.cursor/`, skills, prompt files). Note size so you can budget reading.
- For large repos, fan out one subagent per area below (use `model: sonnet` for reading and searching), give each the repo map, and keep the synthesis and ranking for yourself. Ask each subagent for findings with file paths and evidence, not prose.

## 2. Gather evidence (measure, don't guess)

Collect these before judging; cite them in findings.

- **History:** `git log --oneline` filtered for `fix|revert|regress|bug|hotfix|broke|oops`; `git log --diff-filter=D` for deleted code; files with the most fix commits (`git log --format= --name-only | sort | uniq -c | sort -rn`). Read the diffs of the 10–20 most telling fixes.
- **Feedback speed:** time the real build, test, lint and typecheck commands (`time ...`). Note which run in CI vs only locally, and which don't run at all.
- **Test reality:** count tests per module; find tests with no assertions, snapshot-only tests, heavy mocking of the unit under test, skipped/ignored tests, `sleep`-based timing.
- **Type/lint posture:** strictness flags (`strict`, `noImplicitAny`, `#![deny(...)]`, `mypy --strict`, `-Werror`), suppressions (`any`, `as`, `unwrap`, `# type: ignore`, `eslint-disable`, `#[allow]`, `unsafe`) and their counts.
- **Duplication/legacy:** parallel implementations of the same thing, `old_`/`legacy`/`v1`/`deprecated` paths still importable, dead exports.

## 3. Audit the eight areas

For each, look for the concrete things listed. Skip an area briefly if it truly doesn't apply (e.g. no concurrency → little for model checking) and say why.

1. **Architecture** — unclear module boundaries, stringly-typed or `any`-typed interfaces, duplicate implementations, legacy code an agent could copy as "the pattern", god files, implicit global state.
2. **Static analysis** — architectural rules that live only in docs or heads (layering, "never import X from Y", "always use helper Z"); enforce via dependency-cruiser, eslint `no-restricted-imports`, import-linter, cargo-deny, `clippy` lints, ArchUnit, Semgrep/ast-grep custom rules, stricter compiler flags.
3. **Testing** — uncovered critical behavior, false-confidence tests, places for integration tests, property-based (proptest, Hypothesis, fast-check), differential (old vs new impl, ours vs reference), golden/snapshot with review, and mutation testing (cargo-mutants, Stryker, mutmut) to prove tests bite.
4. **Formal verification** — only for logic where a bug is costly and the state space is small enough to model: concurrency/sync protocols, state machines, money, permissions, parsers, migrations. Consider TLA+/PlusCal or Apalache (protocols), Z3/SMT (constraints, config validity), Kani/Prusti/Creusot (Rust), Lean/Dafny (proofs), explicit contracts/`debug_assert`. Say plainly when it's not worth it.
5. **Runtime correctness** — assumptions to turn into assertions and invariants, newtypes/validated constructors at trust boundaries, deterministic simulation (seeded time/IO/RNG) for concurrent or distributed code, how failures surface in production (logging, crash reporting, health checks, alerts) and what goes silent.
6. **Feedback loops** — CI coverage of what matters, time from edit to signal, reproducible builds (lockfiles, pinned toolchains), hermetic/sandboxed tests, flaky tests, pre-commit hooks, a single fast "check everything" command an agent can run.
7. **Agent instructions** — read every rule, skill and prompt. Classify each instruction:
   - *Enforceable* → name the hook, lint, test or CI check that replaces it (Claude Code hooks, pre-commit, CI gate). Instructions that are enforced can be deleted from prompts, saving tokens.
   - *Needs judgment* → design an eval: 3–5 realistic task prompts, what a pass looks like, how to grade (script where possible, rubric otherwise).
   - Also flag contradictions, stale references to files/commands that no longer exist, and rules so long they won't be followed.
8. **Historical failures** — for each studied bug/regression/failed implementation: what went wrong, and which technique from 1–7 would have caught it and how early. Patterns across bugs are the strongest evidence for prioritizing.

## 4. Each recommendation

Every recommendation has all five parts. Skip any recommendation you can't ground in a file or a measurement.

- **Files:** paths with line numbers where useful.
- **Problem:** the mistake an agent can make today, concretely (ideally one it already made, from history).
- **Fix:** specific tool or technique and how to wire it in.
- **Effort:** S (<2h), M (≤1 day), L (≤1 week), XL (more), with one line on what drives it.
- **Verify:** how to prove it works — e.g. reintroduce a past bug and show the new check fails; mutation score before/after; CI time before/after; eval pass rate.

## 5. Roadmap

Rank by: reliability gained (how many and how severe the mistakes prevented), token efficiency (fewer instructions to read, faster signals, less rework), and engineering effort. Group into:

- **Now** — S/M effort, high reliability gain (usually: a fast single check command, stricter flags, a few lint rules replacing prose rules, CI gaps).
- **Next** — M/L items that need design (property/mutation testing on hot spots, boundary enforcement, runtime invariants).
- **Later** — L/XL or speculative (formal models, deterministic simulation), only where the evidence justifies them.

## Output

Write the full report to a markdown file outside the source tree (scratchpad, or a path the user names), and give the user the path. Structure:

```
# Agent-proof audit: <repo>
## Summary            (5–8 lines: biggest risks, top 3 actions)
## Evidence           (commands run, timings, counts)
## Findings by area   (1–8; each recommendation with the five parts)
## Instruction triage (table: instruction | enforce-with | or eval)
## Historical failures (table: bug/commit | root cause | would-have-caught-it)
## Roadmap            (Now / Next / Later, each item with effort and verification)
## Not checked        (what you skipped and why)
```

In chat, reply with only the summary, the top roadmap items, and the report path. Then stop and wait for the user's review before changing anything.
