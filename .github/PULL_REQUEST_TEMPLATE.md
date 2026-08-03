## Summary

<!-- One or two sentences describing what this PR does and why. -->

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] Refactor (no behavior change)
- [ ] Documentation
- [ ] Test
- [ ] Chore / CI / deps

## Checklist

- [ ] Tests added or updated for the change
- [ ] `cargo clippy --workspace` clean
- [ ] `cargo fmt --check` clean
- [ ] No `.unwrap()` or `.expect()` in production code paths
- [ ] Commit messages follow `type(scope): description` convention
- [ ] All changed files are under 400 LOC
- [ ] License and contribution terms match this repository's `LICENSE`

## Integration / Agent Specifics

- [ ] For MCP updates: `server.json` schema updated/validated and `smithery.yaml` verified.
- [ ] For Claude Plugin updates: `plugin.json` validated via `claude plugin validate`.

## Blast radius

<!-- Which crates, services, or layers does this touch?
     Run `npx gitnexus analyze` if the index is stale, then summarize impact. -->

## Security / secrets

- [ ] No secrets, tokens, or credentials introduced
- [ ] No new `.env` files committed (templates only, never rendered output)
- [ ] Dependencies added or upgraded have been reviewed (`cargo deny check`)
