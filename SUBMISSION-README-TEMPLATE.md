# Submission README template

I copy this over `README.md` at the end. I delete the bracketed notes as I fill them in.

# App name

[One line. What it is.]

## What it does

[The problem, what the app does, and the main path through it. A short list of features.]

## How to run it

```bash
docker compose up --build
```

[The port. Any sample account. Say if none is needed.]

## Tests

[The exact command. One line on what the suite covers.]

## Architecture

[Parts, data model, routes, and how a request moves. The longer version is `docs/ARCHITECTURE.md`.]

## Decisions

[From `docs/DECISIONS.md`. The choice, why, and what I gave up. Include anything I left out.]

## Security

[Only what's true.]

1. Where input is checked, and what I check.
2. How passwords or other sensitive values are stored, if the spec has any.
3. How queries are built, so user input can't change them.
4. What an error response shows, and what it never shows.
5. Where secrets come from. None are in the code or the history.

## Spec change

[What changed, what I changed in the app, and how I checked that the old behavior still works.]

## Harness

[Which files I used and the loop they enforced: spec, tests, small commits, docs. One place they caught a mistake. Session logs are in `chat-logs/`.]

## Known limits

[What the app doesn't do.]
