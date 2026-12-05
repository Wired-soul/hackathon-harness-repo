# Hackathon harness

Agent rules, prompts, templates, and checks for the Antler x Medina Harness Hackathon (Toronto, Saturday 5 December 2026). The application is written during the event, after the spec is revealed. This repo keeps that build test-first, documented, and runnable with `docker compose up --build`.

**Score:** hidden tests, security, correctness under load, architecture, and documentation. Documentation carries extra weight.

**Submit:** a public repo, `docker compose up --build` starts the app, these harness files stay in the tree, and coding-session logs are in `chat-logs/`.

## Pre-flight

Do this before you leave.

- [ ] Docker Desktop is installed on the Mac, and Docker is running
- [ ] `docker compose version` and `curl --version` both print a version
- [ ] This repo is cloned and `git pull` works
- [ ] The GitHub repository is public, and you can push to it
- [ ] Grok Build is installed and logged in
- [ ] A chat assistant is available for the review passes
- [ ] A few GB of disk are free for images
- [ ] `cp .env.example .env` leaves `.env` untracked (`git status` does not list it)

## Day-of runbook

Times are Eastern.

1. **9:30 — Arrive.** Join the network. Start Docker. Run `docker info` and wait until it prints server info. In this clone, `git pull`, then `cp .env.example .env` if `.env` is missing.
2. **10:00 — Kickoff.** When the spec is released, paste `prompts/01-kickoff.md` into the coding agent with the full spec. It writes `docs/SPEC.md` and `docs/REQUIREMENTS.md` before feature code. Read the requirements and correct them if they drift from the spec.
3. **Build loop.** One requirement at a time: failing test, code, passing test, then:

   ```bash
   HEALTH_URL=http://127.0.0.1:8080/health ./scripts/check-compose.sh
   ./scripts/secret-scan.sh
   ```

   Change the URL if the spec uses another port. The check script stops the stack on the way out. Commit the slice. `docker compose up --build` is the only run path.
4. **Twist.** When the mid-event change is announced, paste `prompts/02-twist.md` and the new text. Tests are updated before application code.
5. **5:00 PM — Hardening.** Paste `prompts/03-hardening.md`. Security checklist, load check, docs. Rewrite this README from `docs/README.template.md` so a judge can run the app. Quick start stays `docker compose up --build`.
6. **6:15 PM — Submission.** Paste `prompts/04-submission.md`. Export chat logs into `chat-logs/` as `NN-tool-topic.md`. Run `./scripts/secret-scan.sh`. Push. Confirm the repo is public.
7. **7:00 PM — End.** Stop. Do not push an untested change after the deadline.

## Layout

| Path | Role |
| --- | --- |
| `AGENTS.md` | Rules for the coding agent |
| `CLAUDE.md`, `.cursor/rules/harness.mdc` | Pointers to `AGENTS.md` |
| `prompts/` | Kickoff, twist, hardening, and submission prompts |
| `templates/` | Example Dockerfile and compose file (app + Postgres) |
| `.env.example` | Placeholders only |
| `scripts/` | Compose check, load check, secret scan |
| `docs/` | Architecture, security checklist, testing, decisions, README skeleton |
| `chat-logs/` | Session transcripts for the submission |

## Rules the agent follows

`AGENTS.md` is the source of truth: `docker compose up --build` only, no secrets, the spec read literally, validated input, parameterized queries, transactions for races, tests for every endpoint, docs kept current, and a definition of done.
