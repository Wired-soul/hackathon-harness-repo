# Antler x Medina Harness Hackathon, Win Kit

Saturday, December 5, 2026. Antler office, 214 King Street West, Toronto. Room 612, 6th floor, turn left from the elevators.

This kit is the harness you build before the day. The event gives everyone the same app spec at kickoff. The app code must be written during the event. The harness may be built in advance, and the judges score the harness, the tests, the security, and the documentation, not only the app.

## What is in this kit

1. AGENTS.md, the instructions file you drop into the event repo at kickoff. It steers your coding agent for the whole day.
2. node and python folders, each holding a Dockerfile and a docker compose file for a generic web app with a database. Pick the one that matches the spec language, or the one you and your agent handle fastest.
3. TESTING.md, the test plan and the starter test layouts for both variants.
4. SUBMISSION-README-TEMPLATE.md, the documentation template for the scored repo. The judges read this. Best documentation wins extra points.
5. TWIST-PLAYBOOK.md, the one page plan for the mid event spec change and for the final hour.
6. LAPTOP-CHECKLIST.md, what you verify on your own machine before Saturday.

## Before Saturday

1. Read LAPTOP-CHECKLIST.md and clear every line on your own laptop.
2. Copy this whole kit folder onto your laptop, in a place you can reach in one click.
3. Read AGENTS.md once, top to bottom, so you know what your agent will do before it does it.
4. Read TWIST-PLAYBOOK.md once. The twist is coming. You will be ready for it.

## The run of the day

1. Arrive between 9:30 and 10:30. Doors are locked outside that window, and arrivals after 10:30 cannot take part. Someone is at the door from 10:00 to 10:30 to let you in.
2. Settle in, pick a desk, plug in, open this kit. There are 18 desks, each with a monitor. A second monitor is first come, first served.
3. At 10:45 the spec is revealed. Read it fully before you write a single line of code. Read it twice.
4. Open your public repo, Wired-soul/hackathon-harness-repo, already created for this event. Drop AGENTS.md into the root. Save the full spec into the repo as SPEC.md, word for word, so your agent can reread it at any moment.
5. Pick the node or the python starter and copy its Dockerfile and docker compose file into the repo root. Commit this as the first commit, before any app code.
6. Tell your agent to read SPEC.md and AGENTS.md, write a short plan into PLAN.md, and wait for your go. Read the plan. If the plan matches the spec, say go.
7. Build in small steps. After each feature, the agent writes tests, runs them, and commits. Small green steps beat one big leap.
8. Keep NOTES.md open all day. Every decision, every trade off, every surprise goes in, with the time. This file becomes your documentation gold at the end.
9. When the twist lands, stop. Open TWIST-PLAYBOOK.md and follow it line by line.
10. In the final hour, freeze features. Harden, document, and verify, following the final hour section of TWIST-PLAYBOOK.md.
11. Submit the public repo link before you leave. Winners are announced the day after the event.

## Submission checklist

1. The repo is public.
2. The app starts with docker compose up, with no other setup steps. You proved this from a clean clone in the final hour.
3. The harness files are in the repo, AGENTS.md and every config, skill, prompt, and scaffold file you used.
4. The chat logs from your coding sessions are in the repo, in a folder named chat logs.
5. The README in the repo follows SUBMISSION-README-TEMPLATE.md and tells the judges what the app is, how it is built, and how the harness worked.
6. Tests live in the repo and pass on the final commit.
7. No secrets sit in the code or in the git history. Keys and passwords come from environment variables only.
8. SPEC.md and PLAN.md are in the repo, so the judges can see what you were asked to build and how you planned it.

## One rule above all

Slow is smooth, and smooth is fast. The score comes from a hidden test suite, security, correctness under load, architecture, and documentation. A smaller app that runs clean and reads well beats a bigger app that breaks under the judges hands.
