# Sprites-Codespaces

GitHub Codespaces on [Fly.io Sprites](https://sprites.dev): one sprite per
codespace, and the sprite's own URL is a VS Code editor on your repo.

```bash
sprite-codespace create AnimMouse/some-project
#   cs-some-project is ready
#   https://cs-some-project-<org>.sprites.app
```

Open the URL, sign in with Fly.io, and you are in VS Code (code-server) with
the repo open, a terminal, `git push`, `gh`, your dotfiles and your secrets.
This is the cloud version of
[NixOS-Codespaces-VirtualBox](https://github.com/AnimMouse/NixOS-Codespaces-VirtualBox):
the same model, but nothing runs on your PC.

| | GitHub Codespaces | NixOS-Codespaces-VirtualBox | **Sprites-Codespaces** |
|---|---|---|---|
| A codespace is | a VM | a container on one VM | **a sprite** (a Firecracker VM) |
| Editor at | `*.github.dev` | `http://localhost:800x` | `https://cs-<name>-<org>.sprites.app` |
| Who can open it | you | whoever is on localhost | members of your Sprites org (Fly.io login) |
| `devcontainer.json` | yes | yes | yes, with the real devcontainer CLI |
| No `devcontainer.json` | universal image | `base:ubuntu` image | the sprite itself: node, python, go, rust, java, ruby, bun, deno ... |
| What persists | `/workspaces` | `/persist` | **the whole sprite** and checkpoints |
| Idle | stops after 30 min | always on | stays up 30 min (`IDLE_TIMEOUT`) after you close the tab, then suspends; wakes on the next request. `never` for always on |
| Secrets | Codespaces secrets | `/persist/codespace/secrets` | `~/.config/sprite-codespace/secrets/` |
| Forwarded ports | `*-3000.app.github.dev` | ports on localhost | `<url>/proxy/3000/` or `fly sprite proxy 3000` |

## Setup

You need [flyctl](https://fly.io/docs/flyctl/install/) 0.5.20 or later, logged
in with `fly auth login`, or a Sprites token (from the Fly.io dashboard's
Sprites → Tokens page) in `SPRITE_TOKEN`. Not in `FLY_API_TOKEN`: flyctl
refuses that kind of token there. The standalone `sprite` CLI is no longer
used. You also need `bash`, `jq` and, optionally, `gh`. On Windows, use Git Bash (install
`jq` separately), or run it from the NixOS VM or a GitHub Codespace.

```bash
git clone https://github.com/AnimMouse/Sprites-Codespaces ~/Sprites-Codespaces
ln -s ~/Sprites-Codespaces/sprite-codespace ~/.local/bin/sprite-codespace

mkdir -p ~/.config/sprite-codespace
cp ~/Sprites-Codespaces/config.example ~/.config/sprite-codespace/config   # then edit
```

Configuration can also go in a `.sprite-codespace/` directory in whatever
directory you run `sprite-codespace` from. It holds the same `config` file
and `secrets/` folder, which are read after the ones in
`~/.config/sprite-codespace/`, so they win. This repo's `.gitignore` already
covers the directory, so in a clone of it you can keep everything there:

```bash
cd ~/Sprites-Codespaces
mkdir -p .sprite-codespace && cp config.example .sprite-codespace/config
```

### Secrets

These are `KEY=value` lines, the equivalent of Codespaces secrets, and they
all live in one `secrets/` folder:

```bash
( umask 077; mkdir -p ~/.config/sprite-codespace/secrets
  cat >> ~/.config/sprite-codespace/secrets/all <<'EOF'
NPM_TOKEN=npm_xxxxxxxx
SOME_API_KEY=...
EOF
)
```

Secrets come in four scopes, merged broadest first. A narrower scope
overrides a broader one key by key:

| File in `secrets/` | Applies to |
|---|---|
| `all` | every codespace |
| `owners/<owner>` | every codespace of that org or user, like Codespaces' organization secrets |
| `repos/<owner>/<repo>` | every codespace of that repo, like Codespaces' per-repository secrets |
| `<name>` | one codespace (one sprite) |

The per-owner scope suits a PAT for everything in one org. The per-repo scope
is the one for parallel codespaces of the same repo, such as
`sprites-codespaces-1` and `sprites-codespaces-2` for side-by-side Claude
Code sessions: one file covers all of them, so a fine-grained PAT limited to
that repo can live there:

```bash
( umask 077; mkdir -p ~/.config/sprite-codespace/secrets/repos/AnimMouse
  echo 'GITHUB_TOKEN=github_pat_...' >> ~/.config/sprite-codespace/secrets/repos/AnimMouse/sprites-codespaces )
```

The repo is the last two path segments of its git URL, and its first segment
is the owner. Both are matched without regard to case. `create` takes them
from the URL you give, and `sync` reads them from the codespace's own
`origin`, so existing codespaces pick up new scopes too. Each scope can live
in `~/.config/sprite-codespace/secrets/` or `./.sprite-codespace/secrets/`, or
both. `create` and `sync` list the files they used, never their values.
`all`, `owners` and `repos` can't be codespace names.

Being one folder, it takes one rule to keep tools away from every secret,
such as a `Read` deny rule for Claude Code. Files from the older layout (a
`secrets` file, `repos/<owner>/<repo>.secrets`, `<name>.secrets`) are moved
in on the next `create` or `sync`, never over a file already there.

Secrets reach `postCreateCommand`, the dotfiles install script, and every
terminal. After editing, run `sprite-codespace sync <name>` to push the
change.

**`DOTFILES_TOKEN`** is the exception. With a repo-scoped PAT as the
codespace's token, a private dotfiles repo can't be cloned, because that PAT
can't read it. Put a token that can read your dotfiles repo in `secrets/all` as
`DOTFILES_TOKEN=...`:

- It's used only to clone and update the dotfiles, on the sprite.
- It never reaches a terminal, `install.sh`, or the dev container, so the
  codespace still exposes only the repo-scoped PAT. In devcontainer mode the
  sprite fetches the dotfiles and the container clones that local copy.
- Without it, dotfiles are cloned with the codespace's GitHub token, as
  before.

A fine-grained PAT with read-only *Contents* on just the dotfiles repo is
enough.

**The GitHub token** is how git and `gh` authenticate inside a codespace. A
git credential helper turns it into HTTPS credentials, the way Codespaces uses
`GITHUB_TOKEN`. Inside the codespace, git and `gh` both read `GH_TOKEN` first
and `GITHUB_TOKEN` second, so they always act as the same identity. Tokens
reach the codespace under the name they were given:

| Source, in order of precedence | Lands in the codespace as |
|---|---|
| 1. `GH_TOKEN` in a secrets file | `GH_TOKEN` |
| 2. `GITHUB_TOKEN` in a secrets file | `GITHUB_TOKEN` |
| 3. `GH_TOKEN` in the environment you run `sprite-codespace` from | `GH_TOKEN` |
| 4. `GITHUB_TOKEN` in that environment | `GITHUB_TOKEN` |
| 5. your machine's `gh` login (`gh auth token`) | `GITHUB_TOKEN` |

- Tokens from your environment (3, 4) are used only when no secrets file sets
  either name, so they can never override one that does.
- `gh auth token` (5) is used only when nothing above it is set.
- An empty value counts as unset.
- If a secrets file sets both names, both go through, and `GH_TOKEN` is the
  one in use.

`create` and `sync` say which names were set and from where, never the
values. Inside a GitHub Codespace, 3–5 are that codespace's own token, which
only covers one repo. The script warns about this; put a real token in a
secrets file.

### SSH key: `ssh-auth`

This works like `ssh-auth` in NixOS-Codespaces-VirtualBox. Set `SSH_KEY` to a
private key; a passphrase is fine. Its `.pub` must sit next to it.

```bash
SSH_KEY=$HOME/.ssh/id_ed25519
```

Then, once per sprite boot:

```bash
sprite-codespace ssh-auth repo    # asks for the passphrase; a no-op if already unlocked
```

Each codespace runs its own `ssh-agent` as a sprite service. Your PC's agent
can't be forwarded through `fly sprite exec`. `ssh-auth` uploads the key into
tmpfs, `ssh-add` asks for the passphrase in your terminal, and the key file is
deleted. The decrypted key then lives only in that agent's memory. It survives
the sprite sleeping, but not a reboot. `SSH_AUTH_SOCK` points at the agent in
every terminal, on the sprite or inside the dev container. `create` runs
`ssh-auth` for you when it is run from a terminal.

The key also signs commits, through the agent, as one key does everything in
the VirtualBox setup. Add its `.pub` on GitHub as both an authentication key
and a signing key. GitHub's SSH host keys are installed from GitHub's API, so
`ssh -T git@github.com` doesn't ask you to trust anything. HTTPS remotes keep
using `GH_TOKEN`.

If the prompt is abandoned, for example because the terminal was closed, it
gives up after 2 minutes and the uploaded key file is removed.

## Daily use

```bash
sprite-codespace create owner/repo        # new codespace, native (about 20s)
sprite-codespace create owner/repo --devcontainer   # build its devcontainer.json (1-4 min)
sprite-codespace new scratch              # empty workspace, no repo
sprite-codespace list                     # name, running/suspended/cold, URL
sprite-codespace open repo                # the URL, in your browser
sprite-codespace shell repo               # a terminal in the workspace (inside the container, if any)
sprite-codespace shell repo -- npm test   # one-shot
sprite-codespace sync repo                # after changing secrets, config or your gh login
sprite-codespace rebuild repo             # after changing devcontainer.json
sprite-codespace checkpoint repo "before upgrade"
sprite-codespace ssh-auth repo            # unlock SSH_KEY into the sprite's agent
sprite-codespace status repo              # mode, editor health, SSH key locked or not, idle timeout, CPUs/memory
sprite-codespace sleep repo               # suspend it now instead of waiting out IDLE_TIMEOUT
sprite-codespace logs repo                # when the URL doesn't load
sprite-codespace rm repo                  # destroy it (asks first)
```

`<name>` takes the short form (`repo`) or the full sprite name
(`cs-repo`). Running `create` again on an existing codespace re-runs setup;
it doesn't start over.

### Modes

- **native**: the sprite is the machine and code-server runs on it directly.
  The sprite image already has most language toolchains installed, so there is
  nothing to build. This is the default.
- **devcontainer**: dockerd runs under the sprite's systemd, the official
  devcontainer CLI builds `.devcontainer/devcontainer.json` (features,
  `postCreateCommand` and so on), and code-server runs inside the container.
  Use it with `--devcontainer` for a repo whose `devcontainer.json` does real
  work (pinned versions, features, compose services). Extensions and settings
  listed under `customizations.vscode` are installed too. Extensions come from
  Open VSX, so Microsoft-only extensions such as Pylance are skipped, with a
  note saying so.

`--mode auto` (or `DEFAULT_MODE=auto` in your config) picks devcontainer
when the repo has a `devcontainer.json` and native otherwise, as Codespaces
does. Native is the default because devcontainer mode is slower to create
(about a minute or more, against about 20 seconds) and runs docker on the
sprite.

### Ports

The sprite URL serves the editor, and the editor proxies everything else.
Start a dev server on port 3000 and open
`https://cs-repo-<org>.sprites.app/proxy/3000/`, or use `/absproxy/3000/` for
apps that expect to be served from the root. You can also forward the port to
your machine with `fly sprite proxy -s cs-repo 3000`.

## How it works

```
your machine                                  sprite cs-repo
──────────────                                ─────────────────────────────────────────
sprite-codespace ──fly sprite exec──▶  /usr/local/bin/codespace  (sprite/codespace)
                   (+ uploads:          ├─ /workspaces/repo          the clone
                    config,             ├─ /opt/codespace/{config,secrets,git/}
                    secrets,            ├─ sprite services:
                    signing key)        │    editor  (http_port 8080, behind the sprite URL)
                                        │      native:       code-server on the workspace
                                        │      devcontainer: devcontainer up → code-server in
                                        │                    the container → socat :8080
                                        │    ssh-agent  (when SSH_KEY is set)
                                        └─ systemd: docker.service (devcontainer mode only)
sprite-codespace ──fly sprite config update──▶  idle timeout, CPUs, memory
```

- **The URL is the login.** The sprite URL uses `sprite` auth, which means a
  Fly.io sign-in restricted to the org's admins (Sprites 2's default; `fly
  sprite config update --private-access org_users` widens it to every
  member). That is why code-server runs with
  `--auth none`. `sprite-codespace` refuses to work on a sprite whose URL has
  been made public, because anyone could then open the editor and its
  terminal.
- **Sleeping and waking.** An idle sprite *suspends*: its memory is saved,
  so processes, terminals and the dev container carry on where they were when
  the next request wakes it, in a couple of seconds. After a cold start (the
  platform drops the saved memory after a while), systemd starts docker, the
  editor service runs `devcontainer up` again, which also runs
  `postStartCommand`, and the editor answers within about 10 seconds of boot.
  If the first load fails, refresh.
- **Idle timeout.** As in Codespaces, a codespace stays up until nothing has
  used it for `IDLE_TIMEOUT` (default `30m`, 10s to 24h), then suspends. An
  open editor tab is a connection to the URL and counts as use, so the timer
  starts when you close the last tab, and a build left running in a terminal
  keeps going until then. `IDLE_TIMEOUT=never` keeps the sprite running until
  it is stopped. This is the sprite's own idle setting (Sprites 2), applied
  with `fly sprite config update` on `create` and `sync`; `sprite-codespace
  status <name>` shows it. Compute is billed while the sprite is up.

  To skip the wait, close the tab and run `sprite-codespace sleep <name>`,
  which suspends it at once. Close the tab first: an open tab reconnects and
  wakes the sprite again, and the command warns if one still seems connected.
- **CPUs and memory.** 8 and 8 GiB by default; `MAX_CPUS` (1-16) and
  `MAX_RAM_GB` (up to 32) change them, at create or on the next cold start.
  Over 16 GiB a sprite cannot suspend, so idling stops its processes instead.
- **Persistence.** The entire sprite filesystem persists, including `$HOME`,
  installed packages, docker images and `/workspaces/*`, so this is more
  persistent than real Codespaces. `create` takes a checkpoint of the fresh
  codespace, and `fly sprite restore` rolls back to it.
- **No secrets in URLs or command lines.** Secrets are uploaded as files into
  a `0700` inbox, then moved to `/opt/codespace/secrets` (`0600`) and
  `~/.codespace-secrets` (`0600`). The world-readable
  `/etc/profile.d/codespace.sh` only sources them.

## Limits

- One editor per sprite, because a sprite has one URL. One codespace per
  sprite is also how Codespaces works.
- Extensions come from Open VSX, not the Microsoft Marketplace.
- There's no forwarding of your PC's ssh-agent. `SSH_KEY` gives each sprite
  an agent of its own, which needs `ssh-auth` again after every sprite reboot.
  Anyone who can open the sprite URL gets a terminal, and so can use the
  unlocked key. They can't copy it out of the agent.
