# Harness

I built this for the Antler x Medina harness hackathon. The app gets written after the spec shows up. This repo is how I keep that build test-first and runnable with `docker compose up --build`.

## How I use it

`AGENTS.md` is the rule file. `CLAUDE.md` and `.cursor/rules/harness.mdc` point at it.

When the spec arrives I paste `prompts/01-kickoff.md` into the coding agent, with the spec. On a mid-build spec change I paste `prompts/02-twist.md`. Before I submit I paste `prompts/03-hardening.md`, then `prompts/04-submission.md`.

`templates/` is a compose file and a Dockerfile I adapt. `node/` and `python/` are starters for those languages. I copy one to the repo root once I know the language. `.env.example` is placeholder config. I copy it to `.env` and leave `.env` untracked.

`docs/` is what I fill in as I build: architecture, decisions, testing, a security checklist, and the README I swap in at the end. `TWIST-PLAYBOOK.md` is my note for a spec change. `SUBMISSION-README-TEMPLATE.md` is the shape of that final README. `LAPTOP-CHECKLIST.md` is what I check on the machine first. `TESTING.md` is a starter layout for Node or Python tests.

## Checks

```bash
cp .env.example .env
HEALTH_URL=http://127.0.0.1:8080/health ./scripts/check-compose.sh
./scripts/load-check.sh http://127.0.0.1:8080/health 10 50
./scripts/secret-scan.sh
```

`check-compose.sh` brings the stack up, polls `/health`, then tears it down. I change the URL if the spec uses another port. `load-check.sh` prints status-code counts. `secret-scan.sh` greps for keys and tokens.

## Chat logs

I export each coding session into `chat-logs/` as `NN-tool-topic.md` before I push. See `chat-logs/README.md`. I run the secret scan on them first.
