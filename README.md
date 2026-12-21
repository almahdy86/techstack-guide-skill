# techstack-guide — a Claude skill

A Claude skill that turns an idea into a launched product with AI coding agents (Codex, Claude Code or similar), following one repeatable workflow: brainstorm → 100-question discovery → three planning files → first milestone → Playwright testing → security audit → launch checklist.

The skill itself lives in [`skills/techstack-guide/SKILL.md`](skills/techstack-guide/SKILL.md). Its guidance is written in Egyptian Arabic, and every prompt is kept in English so it can be pasted straight into a coding agent.

## When the skill activates

Claude loads the skill automatically when a request matches its description, for example:

- "I have an idea for a new app, help me plan it before we code."
- "Ask me the discovery questions for this project."
- "Generate design.md, plan.md and AGENTS.md from our brief."
- "Start milestone 1." / "Write Playwright tests for the main flows."
- "Run a security audit on this repo." / "Are we ready to launch?"

Claude then figures out which step the project is at and continues from there. It does not jump to writing code before the product brief and the three project files are approved.

## How it works: the 8-step workflow

| Step | What happens | Output |
|---|---|---|
| 1. Brainstorm | Collect the raw idea in Notion: problem, users, MVP vs later, pages and user journey, references, auth/payments/email/uploads/AI, budget and privacy limits. | One Notion page with the raw project context |
| 2. 100-question discovery | Give the notes to the agent with the discovery prompt. It asks exactly 100 questions in 10 groups, 10 at a time, and keeps a decision log (CONFIRMED / ASSUMED / OPEN / OUT OF SCOPE). | An approved Product Brief and MVP scope |
| 3. Three planning files | The agent writes `design.md`, `plan.md` and `AGENTS.md` from the approved brief, marking unknowns as TBD. | Project context files for the repo root |
| 4. Repo and first milestone | Create the GitHub repo, add the three files, define the goal and first milestone, and build one complete user flow first. No secrets in the repo. | Milestone 1 implemented in small commits |
| 5. Tools | Reference table of the default stack and the main caution for each tool. | — |
| 6. Playwright testing | E2E tests for the riskiest journeys on test/staging data only, with honest pass/fail reporting. | Test suite and report |
| 7. Security audit | A two-pass defensive audit across 10 areas, each graded PASS / FAIL / PARTIAL / N/A / NOT VERIFIED, ending in a launch decision. | Audit report with prioritized fixes |
| 8. Launch checklist | 11 checks covering devices, auth, secrets, tests, audit, email, server, DNS/HTTPS, error tracking, rollback and legal pages. | Go / no-go |

## The four prompts included

1. **100-question product discovery** — an interviewer prompt that challenges assumptions and never invents answers.
2. **Generate the three project files** — produces `design.md`, `plan.md` and `AGENTS.md` (agent rules: read the files first, small reversible commits, no secrets in the browser or GitHub, server-side validation, tests for changed behavior, no production changes without approval).
3. **Start development** — implements Milestone 1 only and reports what was actually done and tested.
4. **Comprehensive security audit** — covers secrets, data/RLS, auth, input/API, supply chain, abuse prevention, browser/network, uploads, operations and business logic. It never claims an app is 100% secure.

Plus a Playwright E2E testing prompt and the basic Playwright commands for a JavaScript project.

## Default stack

| Tool | Used for |
|---|---|
| Notion | Brainstorming and raw context |
| Codex / any coding agent | Questions, planning, project files and development |
| GitHub | Version control (never commit API keys or passwords) |
| Supabase | Database, authentication and storage (review permissions and RLS) |
| Resend | Transactional email (keys stay on the server) |
| Hostinger VPS | Hosting (updates, firewall, backups, monitoring) |
| Cloudflare | DNS, HTTPS and network protection (not a substitute for securing the code) |
| Sentry | Error tracking (no sensitive data in logs) |
| Playwright | Real browser tests on test/staging |

Optional by project: n8n for automation, Clarity or Umami for analytics, plus payment, SEO and AI APIs.

## Installing the skill

**claude.ai (web or desktop app)**

1. Zip the `skills/techstack-guide` folder so the ZIP contains `techstack-guide/SKILL.md`.
2. Open Settings, find the Skills section, and upload the ZIP.
3. Make sure the skill is turned on.

**Claude Code**

Copy the folder into your personal skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r skills/techstack-guide ~/.claude/skills/
```

Or put it in a single project at `.claude/skills/techstack-guide/`.

## Important notes

- Running the security prompt is not proof that an app is secure. Findings must be understood, fixed and tested, and settings the AI can't see must be checked by hand.
- Run tests and audits only against your own app and authorized test environments.

