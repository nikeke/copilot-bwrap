# Copilot and Codex bubblewrap launchers

`copilot-bwrap` runs GitHub Copilot CLI and `codex-bwrap` runs OpenAI Codex CLI. Both use the same Bubblewrap launcher on Tails, with network access and a persistent sandbox home.

## Codex CLI

Keep `codex-bwrap` and its symlink target `copilot-bwrap` together when installing from this checkout. The launcher locates `codex` on `PATH`. It mounts the resolved native executable read-only and includes the companion files when it detects a standalone release. If your `codex` command is a package-manager shim that relies on hidden files, set `CODEX_BIN` to the absolute path of the native executable.

```bash
./codex-bwrap --help
./codex-bwrap -- --version
./codex-bwrap --no-host-codex -- login --device-auth
./codex-bwrap --ro-bind "$HOME/reference" -- exec "Summarize this repository"
```

The default sandbox home is backed by `~/.codex-bwrap/default/home`. When the host `CODEX_HOME` (normally `~/.codex`) exists, the launcher shares it read-write at `~/.codex` inside the sandbox. This includes file-based credentials, configuration, plugins and sessions. If the host directory is missing, an explicit `--hide` overlaps the state mount, or you use `--no-host-codex`, the launcher uses `<state-dir>/home/.codex`. Use `--no-host-codex` on subsequent runs to keep using that state if a host Codex directory is created later.

To sign in without host desktop integration, use `login --device-auth` and complete the sign-in in your host browser. If your account supports API-key login, you can also pass the key over stdin with `printenv OPENAI_API_KEY | ./codex-bwrap --no-host-codex -- login --with-api-key`. Codex can use file-based credentials inside the sandbox. The host Secret Service and the Copilot-specific `--host-keyring-token` option are unavailable to Codex. [Codex authentication](https://learn.chatgpt.com/docs/auth)

Codex accepts the common wrapper options in the table below, including the opt-in X11 and detach options. Place wrapper options first and use `--` to pass an ambiguous flag such as `--help` directly to Codex.

### Command sandbox and approvals

The launcher defaults to Codex's `sandbox_mode="danger-full-access"` **inside Bubblewrap**. Bubblewrap still enforces the host filesystem boundary and disables nested user namespaces, which Codex's Linux command sandbox normally needs. Codex keeps its configured approval policy. For a session with approvals disabled, like Copilot's `--allow-all`, run:

```bash
./codex-bwrap -- -c 'approval_policy="never"'
```

### Network on Tails

The wrapper shares the host network and passes through the existing HTTP proxy variables and Tails preload settings. A statically linked Codex executable needs its own working network configuration because it cannot load the proxychains preload. If your setup uses a Tor-backed HTTP CONNECT proxy, pass its URL through `HTTPS_PROXY`. The launcher does not start a proxy or select a Tor port.

## Copilot CLI

### What it does

- keeps the Tails proxy preload (`LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libproxychains.so.4`)
- forces `HISTFILE=/dev/null` inside the sandbox to avoid a Copilot bug that destroys bash history.
- hides `$HOME`, `/live`, `/run/user/<uid>`, `/mnt`, `/media`, `/run/nosymfollow`, and Tails persistence-backed mountpoints
- hides the current Tails GDM persistence parent (`/var/lib/gdm3`) when its persistence mount is detected
- auto-binds ordinary project directories and skips automatic binds that would undo an explicit `--hide` or re-expose a broad hidden host tree
- binds the host `~/.copilot` by default unless you pass `--no-host-copilot`
- kills the sandbox when the wrapper exits unless you pass `--allow-detach`
- keeps X11 desktop integration off unless you explicitly pass `--allow-x11`

### Usage

```bash
./copilot-bwrap
./copilot-bwrap --allow-all
./copilot-bwrap --allow-x11 --allow-all
./copilot-bwrap --allow-detach --allow-all
./copilot-bwrap --rw-bind "$HOME/Persistent/src/foo" --allow-all
./copilot-bwrap --no-host-copilot login
./copilot-bwrap --host-keyring-token --allow-all
./copilot-bwrap --state-dir "$HOME/.copilot-bwrap/private" --no-host-copilot --allow-all
```

Wrapper options must come before `--`. Everything after `--` is passed to `copilot` unchanged.

## Wrapper options

| Option | Meaning |
| --- | --- |
| `--rw-bind PATH` | Re-expose a host path read-write at the same absolute path. |
| `--ro-bind PATH` | Re-expose a host path read-only at the same absolute path. |
| `--hide PATH` | Hide an additional host path behind an empty tmpfs. |
| `--allow-x11` | Re-expose the host X11 socket and Xauthority for X11-dependent CLI features. |
| `--allow-detach` | Omit `bwrap --die-with-parent` so sandboxed background children may survive after the launcher exits. |
| `--host-keyring-token` | Read the Copilot token from the host Secret Service and pass it in as `COPILOT_GITHUB_TOKEN`. |
| `--state-dir PATH` | Use `PATH` as the host-backed sandbox home store. |
| `--no-host-copilot` | Do not bind the host `~/.copilot`; use a sandbox-private `~/.copilot` under `--state-dir` instead. |
| `--no-host-codex` | Use sandbox-private Codex state under `--state-dir`. |
| `--no-bind-pwd` | Do not auto-bind the current working directory. |

## What `--state-dir` persists

`--state-dir` is not metadata about bubblewrap mounts. It is the real host directory that backs the sandbox home at `/home/$USER`.

The wrapper creates a small home skeleton there, including:

- `home/.config`
- `home/.cache`
- `home/.local/bin`
- `home/.local/share`
- `home/.local/state`
- `home/bin`

Anything a process writes under the sandbox home will persist there across runs.

If you use the default host `~/.copilot` bind, Copilot state still comes from your real `~/.copilot`, and the `--state-dir` copy is mainly for other sandbox-home state.

If you use `--no-host-copilot` or the host `~/.copilot` does not exist, Copilot will use the private copy under:

```text
<state-dir>/home/.copilot/
```

That private tree can contain normal Copilot files such as logs, settings, permissions config, command history, and session state.

## Overriding the default host `~/.copilot` bind

Use:

```bash
./copilot-bwrap --no-host-copilot ...
```

After that, Copilot uses the sandbox-private `~/.copilot` inside `--state-dir`. If you want some different host path instead, disable the default and bind exactly what you want with `--rw-bind` or `--ro-bind`.

## Using the host keyring token

Use:

```bash
./copilot-bwrap --host-keyring-token ...
```

The wrapper looks up the host Secret Service item with:

- `service=copilot-cli`
- `account=<host>:<login>`

where `<host>` and `<login>` come from `~/.copilot/config.json`.
The wrapper falls back to `~/.copilot/settings.json` for older Copilot versions.

When lookup succeeds, the wrapper exports the token as `COPILOT_GITHUB_TOKEN` only for the sandboxed Copilot process and adds `--secret-env-vars=COPILOT_GITHUB_TOKEN` unless you already set that option yourself.

This is useful when Copilot is logged in via the host keyring and the sandbox intentionally hides the session bus and keyring sockets.

## X11 integration

If you need X11-dependent features such as `/copy`, use:

```bash
./copilot-bwrap --allow-x11 ...
```

This re-exposes the host X11 socket and, when set, the host `XAUTHORITY` file. That is a **meaningful security downgrade** compared with the default sandbox:

- X11 access is much broader than clipboard-only access
- a connected X11 client may be able to observe or inject other desktop input/state

So `--allow-x11` is intentionally explicit and off by default.

## Detached sandbox children

By default the wrapper uses `bwrap --die-with-parent`, so the sandbox dies when the wrapper process dies.

If you need Copilot to launch watchdogs, monitors, or other detached helpers that survive after the main Copilot process exits, use:

```bash
./copilot-bwrap --allow-detach ...
```

This does **not** widen filesystem exposure by itself, but it is still a meaningful security and control tradeoff:

- sandboxed background processes can keep running after you think the session is over
- they keep their existing network access
- they keep access to whatever host paths and credentials you exposed to that sandbox

So `--allow-detach` is intentionally opt-in rather than the default.

## Adding more tools later

Most system-installed tools do not need special handling because `/` is available read-only and standard system binaries remain visible.

Special-casing is needed when a tool depends on hidden per-user or persistence-backed paths, for example:

- executables in `~/bin`, `~/.local/bin`, or another hidden home directory
- per-user config or cache under `~/.config`, `~/.cache`, `~/.local/share`, or `~/.local/state`
- user-managed wrappers that expect extra environment or config files such as `~/.torsocks.conf`
- writable persistent state outside the current project tree

If you later install tools such as `cargo`, `uv`, `pipx`, `npm`, `pnpm`, or other home-managed toolchains, the rule is the same: bind only the exact executable and exact config/cache/state paths that the tool needs. Avoid broad binds of `~/.local`, `~/.cargo`, `~/.config`, or `/run/user/<uid>` unless you intentionally want to weaken the sandbox boundary.

## Current Tails GDM persistence mount

Current Tails releases mount persistent greeter settings at
`/var/lib/gdm3/settings/persistent`, below a parent owned by `Debian-gdm`.
Bubblewrap cannot recreate that nested mountpoint while setting up the
sandbox, so the wrapper hides `/var/lib/gdm3` when it detects this
persistence-backed mount. Copilot does not need GDM state, and this keeps the
persistent greeter data outside the sandbox.
