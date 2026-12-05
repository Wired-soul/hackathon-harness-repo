# Testing

I write the test first. Names, status codes, and error text match the spec.

## Workflow

For each requirement id:

1. I write a test that fails because the behavior is missing. The id is in the test name.
2. I run it and confirm it fails.
3. I write the smallest code that passes.
4. I run the full suite.
5. I update the docs if behavior or setup changed.
6. I run `./scripts/check-compose.sh` and `./scripts/secret-scan.sh`.
7. I commit that slice.

## Test command

_I fill this in once I pick the stack._

```bash
# the project's test command
```

## What I cover

- Every endpoint: success, invalid input, and auth when the spec has auth.
- Empty collections, missing records, and the boundary values the spec names.
- Duplicate creates and any other conflict the spec describes.
- Shared state under two concurrent requests. The update is a transaction or one atomic statement.

## Load

`./scripts/load-check.sh` counts status codes. It doesn't replace a correctness test. I run it against `/health` and the busiest route:

```bash
./scripts/load-check.sh http://127.0.0.1:8080/health 10 50
```

A wrong body or a `5xx` is a bug. I write the counts in the README.

## Harness checks

| Check | Command |
| --- | --- |
| Compose and health | `HEALTH_URL=http://127.0.0.1:8080/health ./scripts/check-compose.sh` |
| Status codes under concurrency | `./scripts/load-check.sh URL CONCURRENCY REQUESTS` |
| Keys and tokens | `./scripts/secret-scan.sh` |

`check-compose.sh` tears the stack down when it finishes.
