# AGENTS.md

## Purpose

This repository provides security-sensitive Bubblewrap launchers for GitHub Copilot CLI and OpenAI Codex CLI on Tails. `codex-bwrap` is a symlink to `copilot-bwrap`, and the shared script selects the CLI from the invoked filename.

## Key invariants

- Preserve network access.
- Preserve the Tails proxy preload environment and pass through existing proxy settings. Statically linked Codex builds use their own network configuration.
- Do not widen host filesystem access by default.
- Treat `$HOME`, `/live`, `/run/user/$UID`, `/run/nosymfollow`, and Tails persistence-backed mountpoints as sensitive.
- Any new host exposure should be narrow and explicit.
- Avoid binding session IPC or desktop integration paths unless the change intentionally weakens the sandbox and the reason is documented.
- Keep nested user namespaces disabled. Codex uses the outer Bubblewrap sandbox for commands by default and retains its configured approval policy.
- Keep each launcher's sandbox home separate from its host CLI state. Share existing host CLI state by default, and preserve the private mode selected by `--no-host-copilot` or `--no-host-codex`.

## Editing guidance

- Keep changes small and easy to audit.
- Prefer exact path binds over broad directory binds.
- Prefer Bash built-ins and straightforward shell over clever tricks.
- Keep both launchers usable on Tails. Document special handling in `README.md`.

## Validation

After changing the shared launcher, verify both entry points with their wrapper help and CLI version commands.

```bash
./copilot-bwrap --help
./copilot-bwrap -- --version
./codex-bwrap --help
./codex-bwrap -- --version
```

If you change path exposure logic, also verify both:

1. a normal project directory still works
2. a hidden path does not get re-exposed accidentally
