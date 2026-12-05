# Agent Instructions For This Repo

You are the coding agent for a one day hackathon build. A human operator works with you and approves the plan. The app spec lives in SPEC.md in this repo. These instructions govern how you work from the first minute to the final commit.

## Rule One, Read Before You Build

1. Read SPEC.md fully before you write any code. Read it twice.
2. Read this file fully.
3. If the spec is unclear on any point, write your reading of it into PLAN.md under a heading named Assumptions, and build to that reading. Never guess silently.

## Rule Two, Plan First

1. Write a short plan into PLAN.md before scaffolding. The plan lists the data model, the routes or commands the app must expose, the order you will build them, and the tests you will write for each one.
2. Keep the plan small enough to finish inside the event. Cut anything the spec does not ask for.
3. Wait for the operator to approve the plan before you write app code.

## Rule Three, Docker From The First Commit

1. The repo root holds a Dockerfile and a docker compose file from the first commit.
2. The app must start with docker compose up and nothing else. No manual steps, no local installs, no files that exist only on the operator machine.
3. All configuration comes from environment variables with safe defaults for local running. A sample env file may be committed. Real secrets are never committed.
4. After every major step, restart the stack and prove the app still comes up clean.

## Rule Four, Build In Small Verified Steps

1. Build one feature at a time, in the order set by PLAN.md.
2. After each feature, write tests for it, run the full test suite, and only then commit.
3. Commits are small and named for what they do, for example, add user signup with validation.
4. If a step fails, stop and fix that step. Never stack new work on top of a failing test.
5. Keep functions small and files focused. Prefer plain, readable code over clever code.

## Rule Five, Tests As Features Land

1. Every route, command, and rule in the spec gets at least one test that proves it works.
2. Every input gets a test for invalid data, empty data, and data at the edge of the allowed range.
3. State changing actions get a test that proves the change persisted and a test that proves a repeat call behaves the way the spec says.
4. Run the whole suite before every commit. A red suite means the work is not done.

## Rule Six, Secure Defaults, Always

1. Validate every input at the boundary, type, length, range, and shape, before the data touches logic or storage.
2. Never place a secret, a password, or a token in code, in a test, or in a commit. Read secrets from environment variables.
3. Hash passwords with a strong, standard library function. Never store or log a plain password.
4. Use parameterised queries or the query builder of the framework. Never build a database query by joining strings with user input.
5. Return safe error messages. An error may say what went wrong in plain words. It never shows a stack trace, a file path, a query, or any internal detail.
6. Escape or encode output wherever the app renders user supplied content.
7. Set sensible limits on request size and on repeated failed attempts where the spec touches accounts or uploads.

## Rule Seven, Correctness Under Load

1. Keep request handling free of shared mutable state that can corrupt under parallel calls.
2. Use the database for truth. Wrap multi step writes in a transaction where the framework supports it.
3. Add indexes on fields the app looks up often, once the data model settles.
4. Keep responses small and paginate any list that can grow.

## Rule Eight, Document As You Go

1. Keep NOTES.md updated at every step. Each entry has the time, the decision, and the reason in one or two lines.
2. When you choose one approach over another, write the trade off into NOTES.md at the moment you choose it.
3. Keep the repo README current. What the app is, how to run it, and the shape of the architecture stay true at every commit, not only at the end.
4. Comment code where the reason is not obvious from the code itself. Explain why, not what.

## Absorbing A Mid Event Spec Change

The hosts will add new requirements partway through the event. When that happens, follow this sequence exactly.

1. Stop building. Save your place with a commit, even if the work is mid step, with a message that says work in progress before spec change.
2. Reread the full new spec. Write the changes into SPEC.md, and mark each change clearly at the top under a heading named Spec Changes, with the time it arrived.
3. Update PLAN.md. List what is new, what changed, and what existing work the change touches. Reprioritise. Work the spec already scored stays protected.
4. Check the data model first. If the change needs new fields or new tables, migrate the model before touching routes or logic.
5. Refactor cleanly. Change the smallest surface that satisfies the new requirement. Do not rewrite working features that the change does not touch.
6. Add tests for the new requirement before or alongside the code, the same standard as Rule Five.
7. Run the full suite, restart the stack with docker compose up, and prove the whole app, old features and new, still works.
8. Write the change, the approach, and the trade off into NOTES.md.
9. Tell the operator, in plain words, what changed, what you did about it, and what it cost in time.

## The Final Hour

1. Stop adding features when the operator calls the freeze.
2. Run the full test suite and fix anything red.
3. Clone the repo into a fresh folder, run docker compose up, and prove a stranger can start the app with no other step.
4. Finish the README from the submission template. Judges read documentation closely, and the best documentation wins extra points.
5. Place the harness files and the chat logs in the repo, as the submission rules require.
6. Make one final commit that says final submission, and stop.
