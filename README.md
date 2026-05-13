# Solo Builder Security Audit

A `/security-audit` skill that runs a full security and production-readiness audit on any project — built for solo builders and vibe coders who ship real products without a security team.

**Works with:** Claude Code · Codex CLI · Cursor · any AI coding agent that supports the skills format

---

## Why this exists

I'm a Product Manager, not a developer. I build apps using AI coding tools — a practice often called *vibe coding* — and I ship real products with real users. At some point I realised I had no systematic way to check if what I'd built was actually secure before putting it in front of people.

Traditional security checklists assume you wrote the code yourself and understand every line. This one doesn't. It's designed to be run by your AI coding agent against your codebase, so it can trace data flows, read actual files, and flag real issues — not just give you a generic list of things to worry about.

The checks here came from three sources: real pentest findings on AI-built SaaS products, Anthropic's own security review tooling, and the broader security community. The goal is to catch the things that actually break in vibe-coded apps before attackers find them first.

---

## What it checks

| # | Area | Why it matters |
|---|------|----------------|
| 1 | **Authorisation / IDOR** | #1 finding in AI-built SaaS pentests. Being logged in ≠ being allowed to see that record. |
| 2 | **Supabase Row Level Security** | RLS policies with `true` instead of `auth.uid()` expose every user's data to every other user. |
| 3 | **Webhook signature validation** | An unvalidated Stripe webhook lets anyone trigger payment confirmations with a fake POST. |
| 4 | **Secrets & credentials** | API keys in source code, `.env` not in `.gitignore`, secrets in git history. |
| 5 | **Cryptography** | Weak password hashing (MD5/SHA1), JWT config, HTTPS enforcement. |
| 6 | **Rate limiting** | One viral moment or bot can generate hundreds of dollars in AI API costs in minutes. |
| 7 | **Race conditions in billing** | Parallel requests can redeem single-use coupons multiple times or bypass plan limits. |
| 8 | **Injection & XSS** | SQL injection, `dangerouslySetInnerHTML`, command injection, SSRF. |
| 9 | **CORS, CSRF & security headers** | Wildcard CORS, missing SameSite/httpOnly/Secure cookie flags, no CSP. |
| 10 | **Production config & log hygiene** | DEBUG mode on, stack traces returned to users, PII written to logs. |
| 11 | **Supply chain & dependencies** | Runs `npm audit`, `gitleaks`, and `semgrep` and summarises findings. |
| 12 | **GraphQL security** | Introspection enabled, no query depth/complexity limits. |
| 13 | **Email deliverability** | Supabase default SMTP, missing SPF/DKIM/DMARC records. |
| 14 | **Observability & access logging** | Would you notice if a user scanned 50 different IDs in 2 minutes? If not, IDOR is invisible. |
| 15 | **Bug chains** | Combinations of low-risk findings that stack into critical exploits. |
| 16 | **AI/LLM security** | Prompt injection, PII leaking to LLM providers, unsafe AI output rendering, MCP server trust, excessive agency, memory poisoning, retrieval abuse, resource exhaustion. |
| 17 | **Mobile security** | Insecure token storage (AsyncStorage vs Keychain/Keystore), sensitive data in logs, debug flags in release builds, exported Android components, iOS ATS exceptions, React Native source maps. |
| 18 | **Business logic** | Paywall bypass, workflow step skipping, plan limit bypass, price manipulation, coupon/referral abuse, free trial abuse. AI builds happy paths — it almost never enforces business rules. |

---

## How it works

Every finding gets:
- A **status**: ✅ PASS / ⚠️ NEEDS ATTENTION / ❌ FAIL / N/A
- A **confidence level**: HIGH (confirmed vulnerable) / MEDIUM (unclear input source) / LOW (framework likely handles it)
- An **exact file and line number** for every ⚠️ or ❌

The skill is framework-aware — it won't flag things that React, Next.js, or your ORM already handle automatically.

**Output:**
- Starts with a **security score (0–10)** — one sarcastic line that tells you immediately whether to panic or feel smug
- The full report is written to `security-audit-[project-name]-[YYYY-MM-DD].md` in the project root — every finding with file paths, line numbers, and fix guidance
- The chat session shows a concise summary only: CRITICAL items in full, NEEDS ATTENTION as counts by category, and TOP 3 NEXT STEPS

This keeps the context window clean for follow-up work while preserving the full detail in a durable, committable file.

---

## Installation

### Claude Code

**Option 1 — Clone directly:**
```bash
git clone https://github.com/ricardojpalves/solo-builder-security-audit \
  ~/.claude/skills/security-audit
```

**Option 2 — Just the skill file:**
```bash
mkdir -p ~/.claude/skills/security-audit
curl -o ~/.claude/skills/security-audit/SKILL.md \
  https://raw.githubusercontent.com/ricardojpalves/solo-builder-security-audit/main/SKILL.md
```

### Codex CLI

```bash
git clone https://github.com/ricardojpalves/solo-builder-security-audit \
  ~/.agents/skills/security-audit
```

### Other agents (Cursor, etc.)

Copy `SKILL.md` into whatever directory your agent reads skills from. The file format is standard — name, description, markdown body.

---

## Usage

Navigate to any project directory and run:

```
/security-audit
```

Your agent will read the codebase, trace data flows, run the automated tools (`npm audit`, `gitleaks`, `semgrep`), and produce a report.

---

## Pair with Anthropic's GitHub Action

This skill and [Anthropic's official security review GitHub Action](https://github.com/anthropics/claude-code-security-review) are complementary — they cover different ground:

|  | This skill | Anthropic's GitHub Action |
|--|-----------|--------------------------|
| When | On demand, before launch | Automated on every PR |
| Scope | Full codebase | Changed files only |
| Output | Report file + chat summary | PR review comments |
| Supabase RLS | ✅ | ❌ |
| Webhook validation | ✅ | ❌ |
| AI API rate limiting | ✅ | ❌ (filtered out) |
| Observability | ✅ | ❌ |

**Recommended:** Use both. The Action catches issues as you code; this skill gives you a full pre-launch report.

---

## Contributing

Security is a moving target and this skill is a living document. Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — use it, fork it, improve it.
