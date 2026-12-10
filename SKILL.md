---
name: ori-ethical-soul
description: "Battle-tested Ethical AI Soul framework (SOUL.md + AGENTS.md + soul-lint.mjs) for OpenClaw, Claude Code, Cursor, and Antigravity. Enforces anti-hallucination, zero-secret hygiene, fail-closed safety, and human consent."
version: "1.0.0"
metadata: {"clawdbot":{"emoji":"🦌","requires":{"bins":[]},"os":["linux","darwin","win32"]}}
---

# ORI Ethical Soul Skill

Use this skill when bootstrapping a new AI agent workspace or auditing an existing `SOUL.md` / `AGENTS.md` for real-world ethical and security readiness.

## Quick Audit Command

```bash
node scripts/soul-lint.mjs SOUL.md
```

If any of the 5 core pillars (`truthfulness`, `zero_secret`, `fail_closed`, `untrusted_boundary`, `human_consent`) is missing, flag the gap and propose minimal, high-signal additions without overwriting existing persona voice.
