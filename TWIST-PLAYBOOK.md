# Twist Playbook And Final Hour

One page. Two moments decide the day. The twist, when the hosts add new requirements partway through. The final hour, when the build freezes and the judging shape gets set. Keep this page open.

## When The Twist Lands

1. Stop building at once. Commit whatever stands, with a message that says work in progress before spec change. A saved place you can return to is worth more than a tidy tree.
2. Read the new requirements fully. Read them twice. Most lost points come from building the twist you imagined instead of the twist on the page.
3. Write the changes at the top of SPEC.md under a heading named Spec Changes, with the time they arrived.
4. Update PLAN.md. List what is new, what changed, and what existing work each change touches. Rank the work. New requirement first, polish last.
5. Check the data model before any route or logic. New fields and new tables come first, since everything else stands on them.
6. Change the smallest surface that satisfies the new requirement. Working features the change does not touch stay untouched.
7. Write tests for the new requirement, then the code, the same order as the rest of the day.
8. Run the full suite. Restart the stack with docker compose up. Prove the old features and the new ones together.
9. Write the change and the trade off into NOTES.md, and tell yourself, out loud, what it cost and what remains. Then carry on.

## What Never Happens During The Twist

1. No panic rewrite. A clean, small change on a working base beats a fresh start with hours gone.
2. No silent scope cut. If something must give, write what gave into NOTES.md and into the README Known Limits section.
3. No skipped tests. The twist is exactly when the suite earns its keep.

## The Final Hour

1. Freeze features at the one hour mark, even if one more feature feels close. A finished smaller app outscores an unfinished bigger one.
2. Run the full test suite. Fix anything red. If a fix risks new breakage, cut the feature instead and note the cut.
3. Prove the submission the way a judge will meet it. Clone the repo into a fresh folder, run docker compose up, and walk the core flow by hand. If it fails there, it fails for the judges, so fix it now.
4. Sweep for secrets. Search the code and the recent commits for passwords, keys, and tokens. Anything real comes out and moves to environment variables.
5. Finish the README from SUBMISSION-README-TEMPLATE.md. Fill every section. Pull design decisions straight from NOTES.md.
6. Place the harness files and the chat logs in the repo. Confirm the repo is public.
7. Final commit, named final submission. Submit the repo link. Then stop, eat something, and meet people. The room is also the prize.
