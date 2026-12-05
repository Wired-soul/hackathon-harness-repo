# App name

_What it is, from the spec._

## Quick start

```bash
cp .env.example .env
docker compose up --build
```

The app listens on `http://127.0.0.1:8080`. I change this if the spec uses another port.

## Config

| Variable | Purpose |
| --- | --- |
| `PORT` | Host and container port |
| `POSTGRES_USER` | Database user |
| `POSTGRES_PASSWORD` | Database password. Set in `.env`. I don't commit `.env`. |
| `POSTGRES_DB` | Database name |

## API

_Method, path, request, response, and status codes from the spec._

## Testing

_The test command, and what the suite covers. See `docs/TESTING.md`._

## Architecture

_Short summary. Detail is in `docs/ARCHITECTURE.md`._

## Security notes

_Validation, auth, queries, transactions, headers, and where secrets live._

## Load notes

_The `scripts/load-check.sh` counts, and the limits I set._

## Known limits

_What the app doesn't do._

## How I used the harness

The agent followed `AGENTS.md`. I used the prompts in `prompts/` for kickoff, the spec change, and the last pass. Transcripts are in `chat-logs/`.
