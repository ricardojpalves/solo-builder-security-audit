# Contributing

Contributions are welcome. This skill is maintained as a community resource for solo builders and vibe coders who want to ship more secure products.

---

## What good contributions look like

**Add a new check** if:
- It covers a vulnerability pattern that's common in AI-built or solo-built SaaS
- It's specific enough to be actionable (Claude can check it against actual code)
- It doesn't duplicate what frameworks/libraries already handle automatically

**Improve an existing check** if:
- The current wording is ambiguous or produces false positives
- There's a better way to trace the data flow
- A framework update changes whether the check is needed

**Add a new section** if:
- There's a technology or pattern not yet covered (e.g. a new AI provider, a common mobile auth pattern, a new payment processor)
- Real-world pentest findings or CVEs show a gap

---

## What to avoid

- Generic advice that any LLM would give without reading the code ("make sure to sanitise inputs")
- Checks that flag framework-handled protections as issues (read the framework awareness note in `SKILL.md`)
- Changes that make the skill longer without making it more useful — every check should have a clear, specific thing Claude looks for

---

## How to contribute

1. Fork the repo
2. Make your changes to `SKILL.md`
3. Test it: run `/security-audit` on a real project and check the output makes sense
4. Open a PR with a short description of what you changed and why

If you're adding a check based on a real-world finding (pentest report, CVE, post-mortem), link to it in the PR description. Real-world evidence makes the skill better.

---

## Skill format

The `SKILL.md` file follows the [Claude Code skill format](https://docs.anthropic.com/claude-code):

- YAML frontmatter with `name` and `description` only (max 1024 characters total)
- `description` must start with "Use when..." and describe triggering conditions — not workflow
- Status codes: ✅ PASS / ⚠️ NEEDS ATTENTION / ❌ FAIL / N/A
- Confidence levels: HIGH / MEDIUM / LOW on every finding
- Output section at the end: CRITICAL / NEEDS ATTENTION / PASSED / NOT APPLICABLE / TOP 3 NEXT STEPS

---

## Questions

Open an issue if you're unsure whether something belongs in the skill. Better to ask than to not contribute.
