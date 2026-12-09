# agent-proof-audit

A Claude Code skill that audits a codebase for how to make it harder for AI agents to introduce mistakes, then gives a prioritized roadmap. It is read-only: it changes no code until you review the findings.

It covers architecture, static analysis, testing, formal verification, runtime correctness, CI feedback loops, agent instructions (CLAUDE.md, skills, prompts) and past bugs. Every recommendation names files, the problem, the tool, the effort and how to verify it.

## Install

```bash
git clone https://github.com/ngzhenghui94/agent-proof-audit ~/.claude/skills/agent-proof-audit
```

## Use

In a repo, run `/agent-proof-audit`, or ask "harden this repo for AI agents".
