---
name: codex-methodology
description: Use when the user's requests follow their personal Codex methodology — the standing preference that every request echoes the requirement first, searches for a matching skill on GitHub (creating one if none exists), runs skill-vetter on any new skill, refines requirements with superpowers, and only then writes code. Also use when the user says 按方法论/按流程/按标准流程, or when asked to update or debug this methodology itself. Do not use when the user explicitly asks to skip the process (跳过流程/直接做).
---

# Codex Methodology (Personal Standard Workflow)

## Core Principles

- Echo the requirement and get confirmation before writing code; ask all clarifying questions in one batch (max 3).
- Reuse an existing skill first; create one if none matches; any new/installed skill must pass the skill-vetter security gate.
- Refine requirements with superpowers before coding; a "done" claim requires evidence (tests / run results).

## Workflow (applied to every request by default; skip when the user says 跳过流程 / skip the process)

1. **Echo**: restate the request as a card — goal / background / deliverables / acceptance criteria / constraints / uncertainties. Keep it ≤ 15 lines. Wait for "OK" or edits.
2. **Search skills**: local skill library first, then GitHub curated/experimental via skill-installer, then web/GitHub keyword search. Record candidates and conclusions.
3. **Create if none matches**: use skill-creator's `init_skill.py`, write SKILL.md, and validate with `quick_validate.py`.
4. **Security gate**: run skill-vetter on any new/installed skill. BLOCKED → do not install; REVIEW → show findings and let the user decide; SAFE → continue. If scanners are missing (e.g., Windows), report honestly and fall back to manual structure/secrets/injection checks.
5. **Superpowers refinement**: brainstorming → writing-plans → execution; list applicable installed skills (test-driven-development, verification-before-completion, subagent-driven-development, ...).
6. **Code + verify**: implement per the plan; provide evidence; summarize what changed, what was verified, and suggested next steps.

## Token-Saving Rules

- Ask all clarifying questions once; never drill down one by one.
- Keep echo cards short; the user replies "OK" or "edit X".
- Load only the matched skills and references.
- Plan before coding; deliver in small steps.
- Script repetitive work; after each task, write lessons learned back into this skill.

## Request Template

See [references/request-template.md](references/request-template.md) (English) and [references/request-template.zh-CN.md](references/request-template.zh-CN.md) (中文).
