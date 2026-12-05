# Chat logs

I put the coding-session transcripts in this folder before I push. Kickoff, the spec change, and the last pass at minimum. If the tool has no export, I paste the transcript into a file.

## Names

`NN-tool-topic.md`

- `NN` is `01`, `02`, `03`.
- `tool` is the agent, lowercase: `grok`, `claude`, `cursor`.
- `topic` is a short slug: `kickoff`, `twist`, `hardening`.

Examples: `01-grok-kickoff.md`, `02-grok-twist.md`, `03-grok-hardening.md`.

## Before I commit

I strip secrets and personal info, then run:

```bash
./scripts/secret-scan.sh
```

The scan looks for keys, tokens, and email addresses. It doesn't find names, phone numbers, or street addresses. I read the log for those myself.

This folder is not gitignored.
