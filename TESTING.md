# Testing

I test the behavior a caller sees, not the internals. Each test sets up its own data. I keep the suite fast enough that I actually run it.

## Order

1. The app starts and answers on its health or home route.
2. The main path in the spec, end to end, with valid data.
3. Create, then read the same values back.
4. Update and delete, if the spec asks, including a repeat call.
5. Invalid input: missing fields, wrong types, empty strings, and one step past the limit.
6. Rules the spec states: once only, order, and refusals.
7. Unknown routes, unknown ids, and bad requests return a plain error. No stack trace.

I also send the same create twice and a batch of parallel calls at the main path. The final state matches the spec. No lost or doubled records.

If that falls over, I look for shared memory, a missing index, or a connection opened per request and never closed.

## Node

```text
tests/
  health.test.js
  core-flow.test.js
  validation.test.js
  state-rules.test.js
  load-sanity.js
```

`npm test` from the repo root. I put that command in the README.

## Python

```text
tests/
  test_health.py
  test_core_flow.py
  test_validation.py
  test_state_rules.py
  load_sanity.py
```

`python -m pytest` from the repo root. I put that command in the README.

`load-sanity.js` and `load_sanity.py` are small scripts, not suite tests. For a status-code count I use `./scripts/load-check.sh`.

## Rhythm

A feature and its tests land in the same step. The full suite runs before every commit. A failing test stops me. After a spec change, the new tests come first.
