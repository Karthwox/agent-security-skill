# agent-security-skill

A security skill for AI coding agents. It makes the agent apply security rules **while it builds** a web app or API, instead of leaving protections out until someone asks for them.

Coding agents are good at making an app work and bad at adding what nobody requested: rate limits on paid API calls, server-side checks on who can read what, safe file uploads, protection for destructive actions. This skill gives the agent a short set of rules for exactly those gaps.

Works with **Claude Code**, **Codex** and **Antigravity** (tested on all three).

## What it covers

`SKILL.md` is a short router. It holds the rules that always apply and points the agent to one reference file for the task at hand, so the agent only reads what it needs.

**Always-on rules:** secrets never go in source or client code, and there are no fallback secrets, even for development. Every request is authorized on the server. All input is validated and bounded. No protection is ever disabled to clear an error.

**Four "before you write the handler" rules,** for the places generated code most often goes wrong:

1. Anything that costs money, sends a message or answers the public gets limits.
2. Uploads are checked on the server, by content, not by what the client claims.
3. Destructive and account-level actions need re-authentication or a single-use token.
4. Server requests to user-supplied URLs are checked against private and internal addresses.

**Reference files** in `references/security/`:

| File | Covers |
|---|---|
| `access-control.md` | Tables, routes, roles, row-level security, teams and invitations |
| `secrets.md` | API keys, env vars, deploy config, leaked-key response |
| `abuse-controls.md` | Rate limits, spend caps, bots, exports, public forms |
| `authentication.md` | Login, sessions, password reset, OAuth, sensitive actions |
| `uploads.md` | File and image uploads |
| `outbound-requests.md` | Server-side fetching of user-supplied URLs (SSRF), webhooks |
| `cross-origin.md` | CORS, CSRF, cookies across hosts, security headers |

Input handling, dependencies, data protection and AI-specific features have no dedicated file yet. The always-on rules still apply, and the agent says so in its report.

## How it behaves

- **`SECURITY.md` decision record.** The agent creates one in your project from `assets/SECURITY.template.md`, with an access matrix, a secrets inventory, an abuse-surface table, assumptions, deferrals and accepted risks.
- **Strict by default.** Some hardening (login UI, rate limits, MFA, security headers) can be deferred, but only while the project is local-only, and each deferral is written down. Secrets handling, server-side authorization, input validation and spend caps are never deferred.
- **Exposure gate** (`references/gate.md`). Before anything makes the app reachable by others (deploying, tunnels, sharing a link, real data), the agent stops, tells you what will be exposed, audits the project and resolves every open deferral.
- **Audit mode** (`references/audit.md`). Ask it to review or audit an existing project. It enumerates every route, table, secret and costly call, checks each against the rules, fixes what it safely can, and lists the rest with exact steps.
- **Honest reports.** Every task ends with what was checked, what was fixed and what couldn't be verified.

## Install

Copy this folder into your agent's skills directory, named `agent-security-skill`. These are the locations used in testing:

| Agent | Project-level location |
|---|---|
| Claude Code | `.claude/skills/agent-security-skill/` (or `~/.claude/skills/` for all projects) |
| Codex | `.codex/skills/agent-security-skill/` |
| Antigravity | `.agents/skills/agent-security-skill/` |

For example, for Claude Code:

```bash
git clone --depth 1 https://github.com/Karthwox/agent-security-skill .claude/skills/agent-security-skill
```

Skill locations change between agent versions, so check your agent's documentation if it doesn't pick the skill up. The agent loads it automatically when you build or change a web app or API. You can also ask for it by name.

## What testing showed

The skill was evaluated in a pre-registered study with blinded code review: **[Does a Security Skill Beat a One-Line Reminder? A Blinded, Pre-Registered Test of Agent Skill Files for Safer AI-Generated Code](https://doi.org/10.5281/zenodo.24042353)**.

The honest summary is that **the security content is what helps, not the skill's length or structure**:

- A one-line "follow security best practices" reminder, a security checklist and this skill each cut critical security failures substantially. A length-matched placebo with no security content did not.
- Across the final phase's eight prompts, the skill was **not detectably better than the one-line reminder** (+5 points in failure rate, 95% interval −9 to +19), and it used about 1.7× the tokens of no guidance.
- On the stronger model, the one-line reminder alone removed every critical failure on the original prompts.

So if you only want fewer critical failures, a one-line reminder gets you most of the way. The skill's value is everything around that: the `SECURITY.md` record, the exposure gate, audit mode, and specific guidance for each area when the agent needs it.

Study materials, prompts and results are in the [replication archive](https://doi.org/10.5281/zenodo.23498723).

## Versions

- **[`v0.4-paper`](https://github.com/Karthwox/agent-security-skill/tree/v0.4-paper)** (branch): the exact version evaluated in the paper, kept unchanged for reproducibility. Its internal name was `vibe-skill`.
- **`main`**: the same rules, renamed to `agent-security-skill`, with a few outdated cross-references fixed. No rule has changed.

## Citation

```bibtex
@misc{annadurai2026securityskill,
  title     = {Does a Security Skill Beat a One-Line Reminder? A Blinded, Pre-Registered Test of Agent Skill Files for Safer AI-Generated Code},
  author    = {Annadurai, Karthik},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24042353}
}
```

## License

MIT. See [LICENSE](LICENSE).
