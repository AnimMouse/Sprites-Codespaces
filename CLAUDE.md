# CLAUDE.md

Project context for Sprites-Codespaces: GitHub Codespaces on Fly.io Sprites.
The sibling project, and the source of most of the design, is
[NixOS-Codespaces-VirtualBox](https://github.com/AnimMouse/NixOS-Codespaces-VirtualBox).
Read its `CLAUDE.md` §6 and §8 before re-solving anything about dotfiles,
secrets or devcontainer plumbing. Most of those problems are already solved
there.

---

## 1. Goal

`sprite-codespace create owner/repo` gives you a browser VS Code on that repo,
at the sprite's own URL, with git push, `gh`, dotfiles and secrets working.
With `--devcontainer` (or `--mode auto`), a repo's `devcontainer.json` is
built with the real devcontainer CLI, which keeps `devcontainer.json` files
portable to real Codespaces and to the NixOS VM. Native is the default (§3).

**Success criterion:** one command from a machine with `fly auth login` done
(or `SPRITE_TOKEN` set) gives a working codespace, with no manual steps on the
sprite.

---

## 2. Environment facts — read before proposing anything

| Fact | Consequence |
|---|---|
| The user's PC is Windows with **WSL2 and Hyper-V deliberately disabled** (see the sibling repo's §2) | Never tell the user to use WSL. The local CLI runs from Git Bash on Windows, from the NixOS VM, or from a GitHub Codespace |
| The browser is Firefox, and the user dislikes Electron | The editor is code-server in the browser. Never propose VS Code Desktop or Remote-SSH as the primary interface |
| **Sprites 2 only** (since 2026-12-26). A new sprite is `backend: sprites_2`: Ubuntu 26.04, user `sprite` (uid 1001), passwordless sudo, 8 CPU / 8 GiB / 100 GiB by default, root ext4 on `/dev/nbd0` (network block device), a 512M swap partition | `MAX_CPUS` (1-16) and `MAX_RAM_GB` (≤ 32) set the size. Memory is ballooned: `free` shows almost none available until it is used |
| **Sprites 2 boots systemd** (`init: auto` with the default image) | dockerd is the package's `docker.service`. Our own long-running processes stay sprite services (`sprite-env services`), which the URL proxy and the platform manage |
| The image (`ghcr.io/superfly/s2-default`) has node, python, go, ruby via mise, cargo, java, bun, deno, gh, git and jq. **Not** docker, socat or code-server | Native mode needs no toolchain installs; the agent apt-installs socat and docker |
| The sprite URL defaults to `sprite` auth with `private_access: admins`: a Fly.io login, org admins only (the user chose to keep it, 2026-12-26) | That login is the editor's only lock, and code-server runs with `--auth none` |
| **The local half uses flyctl's `fly sprite`**; the standalone `sprite` CLI was dropped 2026-12-26. A Sprites token from the dashboard goes in `SPRITE_TOKEN`; in `FLY_API_TOKEN` flyctl refuses it (401) | `sp()` wraps every call. `-o` is passed only without `SPRITE_TOKEN` (the token decides the org, and flyctl warns otherwise). `--json` goes after the subcommand |
| The user's `AnimMouse/dotfiles-codespaces` is **GitHub Codespaces only** (its README, 2026-12-15); its `install.sh` does nothing elsewhere | Never set it as `DOTFILES_REPOSITORY`. The agent sets identity, signing, the credential helper and `init.defaultBranch main` at system level itself, so no dotfiles are needed for any of that |

---

## 3. Locked architectural decisions

These are settled. Do not re-open them unless the user explicitly asks.

### One sprite = one codespace
This is the same model as real Codespaces, where each codespace is its own VM.
A sprite has exactly one URL and one `http_port` service, so several editors
per sprite would need path routing, which code-server handles badly. The
sprite name is `cs-<slug>`, and the prefix (`SPRITE_PREFIX`) is what `list`
filters on.

### Two halves
- **`sprite-codespace`** runs on the user's machine. It drives everything
  through `fly sprite` and never reaches the sprite any other way. It also
  owns the sprite's own settings (idle policy, CPUs, memory), through `fly
  sprite create` and `config update`, since those belong to the sprite and
  not to anything running on it.
- **`sprite/codespace`** is the agent. It is uploaded on every
  `create`/`sync`, installed to `/usr/local/bin/codespace`, and also serves as
  the `editor` service's entrypoint.

Keep the local half thin. Logic that touches the sprite belongs in the agent,
where it can be tested by `fly sprite exec` and runs at boot.

### Two modes, native by default
- **native** is the default (the user's choice, 2026-12-26, replacing `auto`):
  both real codespaces ran native, and devcontainer mode is about 30% of the
  agent, slower and heavier. Devcontainer mode is kept, frozen, to revisit
  later; removing it would need the user's explicit decision, since it
  carries the §1 portability goal.
- **auto** (`--mode auto`, `DEFAULT_MODE=auto`): devcontainer if the repo has
  `.devcontainer/devcontainer.json` or `.devcontainer.json`, native otherwise,
  as Codespaces chooses.
- **native**: code-server runs directly on the sprite. The sprite image plays
  the role of the Codespaces universal image.
- **devcontainer**: dockerd runs as systemd's `docker.service` and the
  devcontainer CLI builds the container. code-server runs **inside** the container, and the
  `editor` service runs `devcontainer up`, then code-server, then `socat :8080`
  to the container IP.

### The editor is the `editor` sprite service on `http_port 8080`
The proxy auto-starts it on the first request after the sprite wakes, and it
restarts at boot. In devcontainer mode it is idempotent: every start runs
`devcontainer up`, which also runs `postStartCommand`. It then watches the
container and exits if the container stops, so the sprite restarts it.

### Auth is the sprite URL's, never code-server's
`--auth none` plus sprite-auth URL means no password to generate, store or
show. Who gets past the login is the URL's `private_access` (admins by
default). The local CLI **refuses** to work on a sprite whose URL auth is
`public`. Keep that check.

### Credentials: a GitHub token for HTTPS, optional `SSH_KEY` through an agent on the sprite
A git credential helper that reads `${GH_TOKEN:-$GITHUB_TOKEN}` (gh's own
order), set with `git config --system`, works in any image with or without
`gh`. HTTPS remotes always use it.

`SSH_KEY` (added 2026-10-25, at the user's request) brings back the sibling
repo's `ssh-auth`. `fly sprite exec` cannot forward the PC's agent, so each sprite
runs an `ssh-agent` service, and `sprite-codespace ssh-auth` loads the key
into it:
- The private key goes over `fly sprite exec --file` into a `mktemp -d` under
  `/dev/shm`, which is tmpfs, so it never reaches disk or a checkpoint.
- `ssh-add` prompts on a `--tty` session.
- The directory is removed by the agent's trap, by the local side, and by a
  5-minute sweep.

Only the `.pub` persists, in `/opt/codespace/git/ssh_key.pub`. It also signs
commits, through the agent, unless `SIGNING_KEY` (passphrase-less, copied to
the sprite) is set. One key does authentication and signing, as in the
sibling repo. Do not rewrite HTTPS remotes to SSH: the GitHub token already covers
them, and the agent is empty after a reboot until `ssh-auth` runs again.

### Persistence: the whole sprite, plus checkpoints
There is no `/persist` split. The sprite's disk persists everything, and
`create` takes a checkpoint of the fresh codespace.

### Idle is the platform's (Sprites 2, 2026-12-26)
`IDLE_TIMEOUT` (default 30m, 10s to 24h) is the sprite's `idle_timeout_ms`,
set by the local half on `create` and `sync`; `never` is `auto_idle: false`
(always on), and `0` is refused so nobody gets always-on billing by mistake
(the user's choice). An idle sprite *suspends*, keeping memory and processes.
An open editor tab is a connection, which counts as activity, so the timer
starts when the last tab closes, as Codespaces' does. `sleep` is `fly sprite
suspend`. The Sprites 1 `keepalive` service and its Tasks API hold are gone:
that API is 404 on Sprites 2.

---

## 4. Non-goals

- Do not add a password, OAuth proxy or tunnel in front of code-server. The
  sprite URL's auth is the design.
- Do not run several codespaces in one sprite (§3).
- Do not use Coder, Kubernetes, envbuilder or Podman (same as the sibling repo).
- Do not make the local half depend on anything beyond `fly` (flyctl ≥ 0.5.20),
  `bash`, `jq`, and optionally `gh` and `git`. Not `curl`: `fly sprite api`
  needs it, so prefer `fly sprite config --json` and friends.
- Do not write into the user's checkout. A generated `devcontainer.json` goes
  to `/opt/codespace/devcontainer.json` and is passed with `--override-config`.

---

## 5. Repository layout

```
sprite-codespace      # local CLI: create/new/list/open/shell/sync/rebuild/logs/status/sleep/checkpoint/ssh-auth/rm
sprite/codespace      # in-sprite agent: setup/editor/refresh/rebuild/shell/logs/status/sleep/ssh-auth/ssh-agent
config.example        # ~/.config/sprite-codespace/config template
README.md             # user-facing docs
CLAUDE.md             # this file: design authority
HANDOFF.md            # where things stand, what is untested
.gitignore            # .sprite-codespace/, the per-directory config layer
```

On the sprite:

```
/usr/local/bin/codespace          the agent
/opt/codespace/state/             name, mode, workspace, remote_user, remote_workspace
/opt/codespace/config             non-secret settings, printf %q-quoted (sourced)
/opt/codespace/secrets            KEY=value, 0600 (parsed with jq, never sourced)
/opt/codespace/git/               0700; mounted at /mnt/codespace-git in containers:
                                    id_signing(.pub)  SIGNING_KEY
                                    ssh_key.pub       SSH_KEY's public half (never the private)
                                    known_hosts       GitHub's keys from api.github.com/meta
/opt/codespace/ssh-agent/         0700, agent.sock; the *directory* is mounted at
                                  /mnt/codespace-ssh, so a restarted agent's new socket shows up
/dev/shm/codespace-ssh.XXXXXX/    ssh-auth upload, seconds-lived (tmpfs)
/etc/ssh/ssh_known_hosts2         copy of git/known_hosts, sprite and container
/opt/codespace/dotfiles/          devcontainer mode's dotfiles checkout, fetched on the sprite with
                                  DOTFILES_TOKEN; mounted at /mnt/codespace-dotfiles, which the
                                  CLI clones as --dotfiles-repository (native uses ~/dotfiles)
/opt/codespace/cache/             code-server tarball cache; mounted at /var/cache/codespace
/opt/codespace/devcontainer-cli/  devcontainer CLI, own npm prefix
/workspaces/<name>                the checkout
~/.codespace-secrets              export lines, 0600, sourced by /etc/profile.d/codespace.sh
~/.codespace-inbox/               0700 upload drop; emptied by import_inbox
sprite-env services logs <svc>    service logs (editor, ssh-agent), JSON events; no files on Sprites 2
journalctl -u docker              dockerd's log
/etc/systemd/system/docker.socket.d/codespace.conf   SocketGroup=sprite (see §7)
```

Locally, the config is `~/.config/sprite-codespace/config` plus a
`secrets/` folder holding every secret (`all`, `owners/<owner>`,
`repos/<owner>/<repo>`, `<name>`), and the same in `./.sprite-codespace/`
(relative to the working directory), which is read second and so wins. It is a directory with a
distinctive name, not a bare `./config`, because the CLI *sources* it, and
`~/.ssh/config` exists.

---

## 6. Secrets flow

1. The local CLI merges four scopes, broadest first, each global then local
   (later keys win), all files in one `secrets/` folder per config dir
   (Portable-Codespaces' layout, adopted at the user's request 2026-12-26,
   so one permission rule covers every secret): `secrets/all`, then
   `secrets/owners/<owner>` (every repo of that org or user; its own folder
   because a repo may be named `all`), then `secrets/repos/<owner>/<repo>`
   (added 2026-11-04 so parallel codespaces of one repo share a repo-scoped
   PAT), then `secrets/<name>`. `all`, `owners` and `repos` are refused as
   codespace names. The repo key is the URL's last two path segments, `.git`
   dropped, `..` and odd characters refused; the owner is its first segment.
   Both are matched case-insensitively with `find -ipath`. The older layout
   (a `secrets` *file*, `repos/<o>/<r>.secrets`, `<name>.secrets`) is moved
   in by `migrate_secrets` on `create`/`sync`, never over an existing file;
   the old `secrets` file is parked as `.secrets-file-moving` first, since
   it has the folder's name, so an interrupted move resumes. `create` takes it from its
   argument. `sync` reads `git remote get-url origin` from the workspace in
   the same `fly sprite exec` that makes the inbox, so codespaces made before
   this need no new state. It prints the files used, never values. It
   then places the GitHub token(s) **under the name they were given** (the
   user's table, 2026-11-14, replacing the earlier "one token under both
   names"). In order: `GH_TOKEN` in the secrets → `GH_TOKEN`; `GITHUB_TOKEN`
   in the secrets → `GITHUB_TOKEN`; `GH_TOKEN` in the local environment →
   `GH_TOKEN`; `GITHUB_TOKEN` in the local environment → `GITHUB_TOKEN`;
   `gh auth token` → `GITHUB_TOKEN`. On the sprite, gh and the credential
   helper both read `GH_TOKEN` first, so the precedence holds only if a
   lower source can never place a `GH_TOKEN` above a higher `GITHUB_TOKEN`.
   Hence: the environment is used only when the secrets set neither name
   (the user's exception for an environment `GH_TOKEN` against a secrets
   `GITHUB_TOKEN`); an environment `GITHUB_TOKEN` is likewise dropped when
   the secrets have a `GH_TOKEN`, because it could never be used; and `gh`
   is used only when nothing above it is set. It reports names and sources,
   never values.
   **`DOTFILES_TOKEN`** (2026-11-04) is the one secret that is stored but
   never exported (`PRIVATE_SECRETS` in the agent). A repo-scoped PAT
   cannot read a private dotfiles repo, so `fetch_dotfiles` uses
   `DOTFILES_TOKEN`, else `GH_TOKEN`, else `GITHUB_TOKEN`, by setting `GH_TOKEN` for just its own
   `git clone`/`pull`. Every export path goes through `secrets_public_json`:
   `~/.codespace-secrets`, native `install.sh`, the container's
   `--secrets-file`, and the container's `~/.codespace-secrets`. In
   devcontainer mode the CLI never fetches dotfiles itself: the sprite
   fetches into `/opt/codespace/dotfiles`, which is mounted, and the CLI is
   given the mount path. It uses a path starting with `/` as-is (it only
   expands `owner/repo`, in `DN()` of the bundle), and `safe.directory` is
   set through `--remote-env` for container users other than uid 1001. A
   git URL-scoped credential helper was tried first and rejected: it matches
   the exact URL only, so `repo` and `repo.git` differ.
2. It uploads the result with `fly sprite exec --file` into
   `~/.codespace-inbox` (0700). Values never appear in a command line.
3. `import_inbox` moves it to `/opt/codespace/secrets` (0600).
4. Native mode: the secrets are written as `~/.codespace-secrets` and sourced
   by `/etc/profile.d/codespace.sh`, which `/etc/bash.bashrc` also sources so
   that non-login shells get them. The editor sources it before `exec`, so its
   terminals inherit the values.
5. Devcontainer mode: `--secrets-file` covers `up`, lifecycle commands and the
   dotfiles install. Afterwards the same `~/.codespace-secrets` and profile
   snippet are copied into the container. code-server is started from
   `bash -l`.

---

## 7. Known gotchas — found while building, all encoded as fixes

| Gotcha | Handling |
|---|---|
| **Idle on Sprites 2** is a per-sprite setting: `auto_idle` (`suspend` by default, `warm`, or `false` = always on) after `idle_timeout_ms` (10 s to 24 h, default 30 s) with no exec, shell, connection or keep-awake lease. Measured 2026-12-26 on `cs-probe-v2`: with 2m it suspended at 2:00 after the last exec, woke in about 2 s with processes intact; with `--no-auto-idle` it stayed up past the timeout. The Tasks API (`/.sprite/api.sock`, `/v1/tasks`) is **404**, and the socket has no keep-awake route | `IDLE_TIMEOUT` → `fly sprite create --idle-timeout` / `config update --auto-idle --idle-timeout`, `never` → `--no-auto-idle`. `status` reads `fly sprite config --json` (`.resources.auto_idle`, `.idle_timeout_ms`; absent means the 30 s default) |
| **Pause timing is best measured from inside.** On Sprites 1 the status from `list` reported `cold` while the sprite was held. On Sprites 2 it showed `suspended` within 15 s of the timeout, but this was checked once | For anything precise, a throwaway service writing `date` every 10 s, then look for gaps |
| **`sprite-codespace sleep`** is `fly sprite suspend` | The agent first warns about an established connection on `:8080` (an open tab would reconnect and wake it). Our own probes don't outlive their call |
| **`npm i -g` lands in the active nvm version's directory**, which drops off PATH after `nvm use` | Install the devcontainer CLI with `--prefix /opt/codespace/devcontainer-cli` and symlink it into `/usr/local/bin` |
| **`apt install docker.io` starts systemd's `docker.service`** on Sprites 2, so a second dockerd (the Sprites 1 sprite service) fails on `/var/run/docker.pid`. New exec sessions and services do get a group added with `usermod` (Sprites 1's did not), but the session that ran `usermod` does not | `install_docker` uses `docker.service` and a drop-in, `docker.socket.d/codespace.conf` with `SocketGroup=sprite`, so no supplementary group is needed. It deletes any leftover `docker` sprite service. The editor no longer `--needs docker`; `container_editor` waits for `docker info` |
| **`fly sprite exec --file` uploads land owned by root** on Sprites 2, with the local file's mode (so a 0600 secrets file is unreadable to `sprite`), and create parent directories. The `Uploaded … -> …` lines go to stderr | Still a 0700 inbox made in a separate `exec` first. `import_inbox` chowns its entries, `ssh-auth` chowns the key (`own_uploads`, `chown -h`), and the installer uses `sudo rm` |
| **The devcontainer CLI cannot publish ports** (same as the sibling repo) | `socat` on the sprite to the container IP, which is re-read on every editor start |
| **socat outlives a stopped container** and forwards into nothing | The editor service polls `docker inspect .State.Running` and exits when it is false. The sprite restarts the service, and `container_up` brings everything back (measured: 6 s) |
| **Every Sprites 2 sprite has a built-in `http` service** (endpoint 8080, no process). Ours, `editor`, declares 8080 too, and the URL reaches it | One `editor` service. `register_editor_service` deletes and recreates it |
| **Lookups go through `fly sprite list --json`** (`.sprites[].name/status/url/url_settings.auth`), which matches the old shape. `fly sprite info --json` and `config --json` also exist now | `sprite_list` / `sprite_json`. A failed list suggests `SPRITE_TOKEN` when `FLY_API_TOKEN` is set |
| **Inside a GitHub Codespace, both `$GITHUB_TOKEN` and `gh auth token`** are that codespace's token, scoped to one repo | Warn when `CODESPACES=true` and the token came from the environment or `gh`. A token in a secrets file outranks both |
| **Reading the Sprites API token is blocked** for Claude by the auto-mode classifier (Sprites 1, 2026-10), so the URL proxy was not curl-tested from here. Passing `$SPRITE_TOKEN` through to flyctl, without printing it, works | Test the editor inside the sprite (`curl localhost:8080/healthz`) and ask the user to open the URL |
| **`fly sprite exec` prints `bind: warning: line editing not enabled`** from the sprite's `.bashrc` | Harmless. Filter it when reading output |
| **The code-server installer draws a progress bar on stderr** | Send install output to `/opt/codespace/logs/code-server-install.log` |
| **No swap files** (2026-12-26). Sprites 1 had a local ext4 `/tmp` (`/dev/vdb`) for them; Sprites 2 has only the root on `/dev/nbd0`, a network block device, where swap made a sprite unstable (2026-10-28) | `SWAP_SIZE` was removed in favour of `MAX_RAM_GB`. Sprites 2 has a 512M swap partition of its own |
| **A full local disk stopped a Sprites 1 sprite for good** (`Storage not ready`, 503) | When testing, never fill a sprite's disk |
| **A deleted `editor` service's code-server once kept running** (Sprites 2, 2026-12-26: switching a codespace from native to devcontainer). It held `:8080`, the new socat could not bind, and `wait_for_editor` took the old editor's `/healthz` for success. A plain delete, a delete after suspend, and delete-then-recreate did not reproduce it | `register_editor_service` waits up to 20 s for `:8080` to be free after the delete, then kills whatever still listens on it, with a warning. A native → devcontainer → native round trip after the fix ended with the right listener each time |
| **Over 16 GiB a sprite cannot suspend** (API docs); idling warm-stops it, which ends its processes. Some network policies prevent suspend too | `MAX_RAM_GB` over 16 prints a note |
| **Real cold start, devcontainer mode** (2026-12-26, `fly sprite stop --cold`, then an exec) | systemd started docker, the `editor` service re-ran `devcontainer up`, and `/healthz` answered about 10 s after boot |
| **A sprite keeps a TTY exec session alive after its client goes away.** A killed `ssh-auth` left `ssh-add` waiting at its prompt indefinitely, holding the uploaded key, and live sessions can keep a sprite awake | `ssh-add` runs under `timeout --foreground 120`, so the session ends and the trap removes the key directory. Plain `timeout` puts `ssh-add` in a background process group, where reading the terminal stops it with SIGTTIN. Inspect with `fly sprite sessions -s <sprite> list` and `kill <id>` |
| **`readpassphrase` flushes pending input** (`TCSAFLUSH`), so a passphrase piped in before the prompt appears is discarded | Only matters for testing. Drive it with `script -qec` and a delay of 15 s or more before writing the passphrase. Real typing is unaffected |
| **A bare `exec` (no shell) does not search `/usr/sbin`** (`sprite exec -- swapon` reported `executable file /usr/bin/swapon not found` on Sprites 1) | Wrap one-off commands in `bash -c` |
| **The devcontainer CLI gives the container user the sprite user's uid** (`node` became 1001), through `updateRemoteUserUID` | This is what lets the container reach the 0700 `/opt/codespace/git` and `/opt/codespace/ssh-agent` mounts. Observed with `javascript-node`. An image that sets `updateRemoteUserUID: false` would lose both |
| **The old dotfiles left `gpgsign = false` behind.** Their `bin/git-signing-setup` wrote `commit.gpgsign = false` to `~/.config/git/local` when it found no key, and user level beats system level. Found 2026-12-15 on `cs-ipm-simplified-1`, which was committing unsigned. Native codespaces from that time also have `~/.gitconfig` and `~/.bash_profile` symlinked into an old `~/dotfiles`, whose `bash_profile` reruns that script on every login | Nothing automatic; it's a one-off. Per codespace: remove `~/.config/git/local`, the two symlinks and `~/dotfiles`, and drop `DOTFILES_REPOSITORY` from the config, then `sync`. Devcontainer codespaces: rebuild |
| **The sprite image ships `~/.gitconfig` with `user.name = Sprite`, `user.email = noreply@sprites.dev`.** Global beats system, so commits were authored by "Sprite" despite the right identity in `/etc/gitconfig` | `native_configure` unsets those two values **only when they are exactly the image defaults**, so an identity your dotfiles write to `~/.gitconfig` still wins |
| **The dotfiles clone ran without `GH_TOKEN`** (native mode): the repo clone sourced the secrets, but the dotfiles clone did not, so a private dotfiles repo failed with `could not read Username` | `apply_dotfiles_native` exports the secrets in its subshell *before* cloning. A `403` instead of `could not read Username` shows that the helper did send a token |
| **A `DOTFILES_INSTALL_COMMAND` typo** (the user's config had `install.sh.`) silently fell through to symlinking | Warn that it is not in the repo, then try the usual install scripts, as Codespaces does without a command |
| **A passphrase-protected key set as `SIGNING_KEY`** is rejected, and that is easy to mistake for `ssh-auth` not working | The warning names `SSH_KEY` as the option for passphrase-protected keys |
| **Open VSX, not the Marketplace** (same as the sibling repo) | Install `customizations.vscode.extensions` one by one and skip failures with a note. The sha256 marker of the customizations avoids reinstalling on every boot |

Carried over from the sibling repo, and still true here: `--remote-env` and
`--secrets-file` do not persist past `up`; the dotfiles clone runs before any
credentials exist (fixed here with the `GIT_CONFIG_*` credential helper via
`--remote-env`); `devcontainer up` with no workspace path opens no folder; the
CLI refuses to guess a `devcontainer.json`; and liveness is checked by
probing `/healthz` over HTTP, never with `pgrep`.

---

## 8. Working agreements

- Run `shellcheck -x sprite-codespace sprite/codespace` before every commit.
  It must come out clean.
- Test against a real sprite. `create` a throwaway `cs-*`, then `sync` to push
  agent changes to it. **A failed shellcheck in a `&&` chain once meant a test
  ran the old agent**: run `sync` as its own step, then test.
- Throwaway sprites cost money. Destroy the ones you created when you are
  done, but only after the user agrees. `destroy` cannot be undone and takes
  every checkpoint with it.
- Comments explain *why*, as in the sibling repo. Match its tone.
- Never print secret values, not even while debugging. Test for presence
  instead (`test -n "${GH_TOKEN:-$GITHUB_TOKEN}" && echo present`).
- If something in §3 looks wrong given new evidence, say so and explain the
  tradeoff. Don't silently substitute an alternative.
