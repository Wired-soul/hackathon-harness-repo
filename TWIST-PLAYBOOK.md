# Twist

When the spec changes I stop. Then I do this in order.

1. Commit what I have, even mid-step. Message: `work in progress before spec change`.
2. Read the new text twice.
3. Paste `prompts/02-twist.md` into the agent with that text.
4. Put the new text in `SPEC.md` and `docs/SPEC.md` under `Spec Changes`, with the time.
5. Update `PLAN.md` and `docs/REQUIREMENTS.md`. New ids get new numbers. I edit changed ids in place. I don't renumber.
6. If the data model changes, I do that before routes.
7. Tests for the new behavior fail first. Then I change the code.
8. The full suite passes, and `docker compose up --build` still comes up. Old behavior still works.
9. I write the tradeoff in `docs/DECISIONS.md`.

I don't rewrite the app. If I cut something, I write it in `docs/DECISIONS.md` and in the README's known limits. I don't skip the tests.

## Before I submit

1. I stop adding features.
2. I fix a failing suite, or I cut the feature and note the cut.
3. I clone fresh and run `docker compose up --build`. I walk the main path by hand.
4. I run `./scripts/secret-scan.sh`.
5. I replace the README from `SUBMISSION-README-TEMPLATE.md`.
6. Chat logs are in `chat-logs/`. The repo is public.
7. I commit, push, and stop.
