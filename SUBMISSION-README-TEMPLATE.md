# Submission README Template

Copy this file into the event repo as README.md during the final hour and fill every section in. Judges score architecture and documentation by reading this file, and the best documentation wins extra points. Short, true, and complete beats long and vague. Bracketed notes tell you what belongs in each section. Delete the bracketed notes as you fill them in.

# App Name

[One line. What the app is and who it serves, in plain words.]

## What The App Does

[Three to six lines. The problem from the spec, what the app does about it, and the main journey a user takes through it. Name the core features as a short numbered list.]

## How To Run It

The app starts with one command and no other setup steps.

    docker compose up

[State where the app answers once it is up, for example, the app answers on localhost port 3000. State any sample data or sample account the judges can use, and say plainly if none is needed.]

## How To Run The Tests

[One command, copied exactly as it runs, for example npm test or python -m pytest. One line on what the suite covers.]

## Architecture

[One short paragraph, then a simple picture in words or in a plain text diagram. Cover these points.]

1. The shape of the app, its main parts and what each part owns.
2. The data model, the main records, their fields in brief, and how they relate.
3. The routes or commands the app exposes, grouped by purpose.
4. How a request flows through the app, from arrival to storage to response.

## Design Decisions

[Pull these from NOTES.md. For each real decision, give the decision, the reason, and the trade off in two or three lines. Judges reward honest trade offs. Cover at least the data model choice, the validation approach, and anything you chose to leave out of scope and why.]

## Security Notes

[Cover the protections that are actually in the build. Write only what is true.]

1. Input validation, where it happens and what it checks.
2. How passwords or sensitive values are handled, if the spec touches them.
3. How database queries are built, and why user input cannot bend them.
4. What error responses show, and what they never show.
5. Where secrets come from, and confirmation that none sit in the code or the history.

## Handling The Spec Change

[Describe the mid event requirement change in two or three lines. Then say what you changed, what you protected, and how you proved the whole app still worked after the change. This section shows the judges the harness earning its keep.]

## The Harness

[This is the heart of the event. Describe the harness you built in advance and how it steered the build.]

1. The files in the harness, and what each one does, AGENTS.md first.
2. The workflow the harness enforced, plan first, small verified steps, tests as features landed, documentation as decisions were made.
3. One or two moments where the harness changed the outcome, for example a test that caught a break, or the spec change sequence that kept the build clean.
4. The chat logs from the coding sessions sit in the chat logs folder of this repo, as the submission rules require.

## Known Limits

[Two or three honest lines. What the app does not do, what you would build next with more time. Honesty here builds trust in everything above it.]
