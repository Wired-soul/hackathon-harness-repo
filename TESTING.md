# Testing Plan And Scaffolding

The judges clone the repo and run a hidden test suite against the app. Your own tests do two jobs. They prove to you, during the day, that each feature works. They show the judges, after the day, that the work was built with care. Test early, test small, test at every step.

## What To Test First, In Order

1. The health of the whole thing. The app starts, answers on its port, and returns a sane response on its home route or its health route.
2. The core flow of the spec, the one journey the app exists to serve, end to end, with valid data.
3. Creating and reading data. A record created through the app can be read back with the same values.
4. Updating and deleting, if the spec asks for them, including what happens on a repeat call.
5. Validation. Every input, tested with missing data, wrong types, empty strings, and values just past the allowed limit.
6. State rules. Anything the spec says must happen once, must be ordered, or must be refused under some condition.
7. Error behaviour. Unknown routes, unknown record ids, and malformed requests return safe, plain errors, never a stack trace.

## How To Write Tests A Hidden Suite Would Reward

1. Test behaviour, not internals. Call the app the way a user or a judge would, through its routes or its commands, and assert on the visible result.
2. Cover the edges. Zero, one, and many items. The smallest allowed value and the largest. The value one step past each limit, which must be refused.
3. Cover invalid input on every field. A hidden suite will send numbers where text belongs, text where numbers belong, empty bodies, and bodies with extra fields. The app must refuse them cleanly and stay up.
4. Cover repeats. Send the same create call twice. Fetch the same record twice. The app must behave the way the spec says, every time, with no corruption.
5. Cover concurrency in a simple way. Fire a batch of parallel calls at the core flow and assert the final state is correct. Tools for this sit in the load sanity section below.
6. Name tests for the rule they prove, for example, signup refuses an email with no at sign, so a failing test tells its story on its own.
7. Keep tests independent. Each test sets up its own data and cleans up after itself, so order never matters and one failure never poisons the rest.
8. Keep tests fast. A suite that runs in seconds gets run at every step. A slow suite gets skipped, and skipped tests protect nobody.

## Load Sanity, The Simple Version

1. Once the core flow works, run a short burst of parallel requests against it, fifty to two hundred, with a simple tool such as the built in fetch in a small script, or a bench tool already on your machine.
2. Watch three things. Every response comes back. The status codes are the ones you expect. The data at the end is correct, with no lost or doubled records.
3. If the app falls over, look for the usual causes first, shared state in memory, a missing database index, or a connection opened per request and never closed.
4. Write one small load script into the repo under tests, so the judges can see the app was checked under load on purpose.

## Starter Layout, Node Variant

The layout below suits a Node app with the built in test runner or a common framework runner. File names stay as they are, since names are identifiers.

    tests/
      health.test.js        proves the app starts and answers
      core-flow.test.js     proves the main journey of the spec, end to end
      validation.test.js    proves invalid input is refused cleanly on every field
      state-rules.test.js   proves ordering, once only rules, and refusals
      load-sanity.js        a small script, not a test, that bursts the core flow

Run the suite with one command from the repo root, and keep that command in the README.

    npm test

## Starter Layout, Python Variant

The layout below suits a Python app with pytest. File names stay as they are, since names are identifiers.

    tests/
      test_health.py        proves the app starts and answers
      test_core_flow.py     proves the main journey of the spec, end to end
      test_validation.py    proves invalid input is refused cleanly on every field
      test_state_rules.py   proves ordering, once only rules, and refusals
      load_sanity.py        a small script, not a test, that bursts the core flow

Run the suite with one command from the repo root, and keep that command in the README.

    python -m pytest

## The Rhythm For The Day

1. Feature lands, tests for that feature land in the same step.
2. Full suite runs before every commit.
3. A red test stops the line. Fix it before anything new begins.
4. After the spec change lands, new tests for the new requirement come first, then the code that satisfies them.
