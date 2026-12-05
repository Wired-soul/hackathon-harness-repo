# Architecture

I fill this in before feature code, and I update it when behavior changes.

## Overview

_What the app does, in the spec's words._

## Components

| Piece | Responsibility |
| --- | --- |
| app | _The process that serves the spec_ |
| db | _Postgres, or "removed" if the spec needs no database_ |

## Data flow

_Path from client to store and back. Real route names._

```mermaid
flowchart LR
  Client[Client] --> App[App]
  App --> Db[Postgres]
```

I replace this diagram with the real one.

## Key decisions

I point at `docs/DECISIONS.md` instead of repeating the entries here.

## Failure modes

- The app process exits. The example compose uses `restart: "no"`, so a crash stays visible. _What a bad request returns._
- The database is down. The app waits on the db healthcheck at startup. _What it returns if the database fails later._
- Bad input is rejected at the boundary. _The status code._

## Scaling notes

One app process and one Postgres volume. _What breaks first under load, and what I bounded: body size, list size, rate limit._
