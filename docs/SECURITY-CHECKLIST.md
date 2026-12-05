# Security checklist

I tick a box only after I've looked at the code. Exceptions go in `docs/DECISIONS.md`.

- [ ] Input validation. Every field is checked for type, length, and allowed values before use. Path and query ids too.
- [ ] Auth. The spec's auth is enforced on every protected route. I don't add accounts the spec doesn't ask for.
- [ ] Injection. Queries are parameterized. I don't build SQL, shell, or HTML by sticking raw input into a string.
- [ ] Races. A read-modify-write or a multi-row update runs in a transaction, or as one atomic statement.
- [ ] Secrets. `.env` is untracked. The image and the repo have no passwords, tokens, or keys. `./scripts/secret-scan.sh` exits 0.
- [ ] Rate limiting. Public write routes have a simple limit, and the numbers are in the README. If the spec has no public writes, I say so in `docs/DECISIONS.md` and skip this.
- [ ] Errors. Clients get a stable body and a status code. No stack traces, file paths, or query text.
- [ ] Headers. `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and a frame policy that denies framing unless the spec needs it.
- [ ] Dependencies. Versions are pinned. I don't add a package for a job the standard library does.
- [ ] Logging. Method, path, and status. No bodies, tokens, passwords, or personal data.
- [ ] Containers. The app runs as a non-root user. Compose uses the env file. Healthchecks pass. Secrets aren't baked into the image.
