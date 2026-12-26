# HANDOFF

Sprites-Codespaces was built and tested from a **GitHub Codespace**
(2026-10-22 to 2026-12-26), against org `isak-fire-protection` on
api.sprites.dev. On 2026-12-26 it moved to Sprites 2 and flyctl. Read `CLAUDE.md` first: it holds the design, the locked
decisions and the gotcha list. This file covers where things stand, how to
get access, what is open, and what has not been proven yet.

---

## Start here

1. **Access.** The local half is flyctl only (`fly sprite`, v0.5.42 here).
   This Codespace has `SPRITE_TOKEN` set to an org token for
   `isak-fire-protection` (a macaroon with no expiry or name limit). flyctl
   reads it as is; don't print it. A Sprites token in `FLY_API_TOKEN` is
   refused with a 401, which `sprite_list` points out.
2. **Don't read the user's config.** `.claude/settings.json` denies `Read` on
   `./.sprite-codespace/**` and `~/.config/sprite-codespace/**`, which hold
   secrets. Ask the user about its contents instead. To test without that
   layer, run from a scratch directory with `SPRITE_CODESPACE_CONFIG` pointing
   at a test config dir: the `./.sprite-codespace/` layer is relative to the
   working directory.
3. **Test on throwaway sprites** named `cs-*`, run `sync` as its own step
   before testing (see `CLAUDE.md` §8), and destroy them when done, **only
   after the user agrees**. Never `sync` the user's own codespaces without
   asking: it restarts the editor and cuts their terminal sessions, which
   may be running Claude Code.

---

## Where things stand

| | |
|---|---|
| Branch | `main`. The Sprites 2 / flyctl move is `74959e7` (2026-12-26) |
| Platform | **Sprites 2 only.** New sprites are `sprites_2` by default. The user destroyed both Sprites 1 codespaces (`cs-ipm-simplified-1`, `cs-tend-1`) on 2026-12-26, so nothing on Sprites 1 is left to support |
| Sprites | None. The throwaway `cs-probe-v2` was destroyed after testing, with the user's OK; the org has no sprites |
| Decided 2026-12-26 | Drop the standalone `sprite` CLI at once; `IDLE_TIMEOUT=never` for always on (`0` refused); `SWAP_SIZE` replaced by `MAX_CPUS`/`MAX_RAM_GB`; keep the URL's `private_access: admins`; **native is the default mode** (was `auto`), devcontainer kept as opt-in, to revisit later whether to remove it |
| Versions seen | code-server 4.151.0, `@devcontainers/cli` 0.93.0, docker 29.1.3, sprite-env 0.1.0 (sprite version 2.0.23), Node 26 on the sprite, kernel 6.1.189-s2, flyctl 0.5.42 |

---

## Sprites 2 move (2026-12-26): what changed

- **Local:** `sp()` is `fly sprite`; `--json` after the subcommand; `-o`
  only without `SPRITE_TOKEN`. New `idle_settings`, `resource_settings`,
  `apply_sprite_settings` (create and sync) and `sprite_settings_line`
  (status). `sleep` is the agent's tab check, then `fly sprite suspend`.
  `SWAP_SIZE` and `IDLE_TIMEOUT` are no longer pushed to the agent.
- **Agent:** keepalive service, Tasks API and swap code removed. Root-owned
  uploads are chowned. dockerd is systemd's `docker.service` with
  `SocketGroup=sprite`. Logs come from `sprite-env services logs` (no files
  under `/.sprite/logs`). `register_editor_service` waits for, and if need be
  clears, `:8080` (see `CLAUDE.md` §7).
- **Not used, but available:** `--init systemd`, `--image` (a sprite built
  from an OCI image), `--service` at create, `fly sprite keep-awake` (a
  1-hour lease from outside; needs a full-access token), automations
  (cron), `fork`, network policy.

---

## Verified on real sprites

| What | Result |
|---|---|
| `create` native (`octocat/Hello-World`) | Ready in about 33 s |
| `create` devcontainer (`microsoft/vscode-remote-try-python`) | Ready in about 2:50, including `postCreateCommand` (pip install) and 4 of 5 extensions. Pylance was skipped: not on Open VSX |
| `new scratch` | Ready in about 28 s, **and opened in the browser by the user**: the URL proxy, Fly.io login and websockets all work |
| `shell -- cmd`, both modes | Lands in the workspace as the right user (`vscode` in the container), with `CODESPACE_NAME`, `GH_TOKEN` and git `user.name` set |
| `sync` | Re-pushes config and secrets, restarts the editor |
| `rebuild` | Recreates the container in about 42 s |
| Sleep and wake | Went `warm` after about 1 min idle, then `cold`, and the editor answered within 1 s of waking |
| Container stopped under the editor | Healed itself in 6 s through the watchdog. Stopping the service leaves no stray `socat` |
| `list`, `status`, the checkpoint taken on `create` | Work |
| `SWAP_SIZE` | On a throwaway sprite: created at 2G, re-enabled by an editor restart after `swapoff`, resized to 1G, an invalid value only warned, and `0` removed the file |
| `./.sprite-codespace/` config layer | `SSH_KEY` and `SWAP_SIZE` read from it alone, with the global config dir empty |
| `SSH_KEY` + `ssh-auth`, native | Passphrase prompt through `--tty`, then `Identity added`, `status` shows `unlocked`, a second run says already unlocked, `/dev/shm` left empty. In the shell: `SSH_AUTH_SOCK` set, `ssh-add -l` lists the key, `git commit` is SSH-signed, and `ssh -o BatchMode=yes -T git@github.com` gets past host-key checking (the test key is not on GitHub, so it then gets `Permission denied`, as expected) |
| `SSH_KEY` + `ssh-auth`, devcontainer (`vscode-remote-try-node`) | Same results inside the container. The container user `node` is uid 1001, which settles the `updateRemoteUserUID` assumption below |
| Abandoned `ssh-auth` (client killed at the prompt) | The session and the key directory were both gone 140 s later, through the 2-minute timeout |
| GitHub token precedence (first version) | Superseded by "Token names" below, which was also run on a sprite |
| First real use (`cs-ipm-simplified`, 2026-10-26) | Showed three bugs, all fixed and re-tested on a throwaway sprite: commits authored as `Sprite` (the image's `~/.gitconfig`), the private dotfiles clone missing its token, and the install-command typo passing silently. The fourth problem was the config itself: a passphrase-protected key was set as `SIGNING_KEY` instead of `SSH_KEY` |
| `IDLE_TIMEOUT` (native, set to 3m) | One editor request, then no traffic: the task was renewed each minute, the sprite stayed up the full 3 minutes (a clock service showed no gap), then was released and paused within 10 s. `status` shows the timer. `0` removes the service and the task, and an invalid value warns and uses 30m |
| `sleep` (default 30m timeout) | Editor active, task held → `sleep` → task released, and a clock service showed the pause 53–63 s after the command ended. `status`: "put to sleep 2m ago". One editor request re-armed it (task held, "last active 1m ago"). The open-connection warning shows with a socket held on `:8080` and not without. Untested: whether a real browser tab, once closed, leaves a pooled proxy connection behind that would trigger the warning falsely |
| `SWAP_SIZE` on `/tmp` (2026-10-28) | Moved off the network disk `/var/lib/docker` after instability. On throwaway sprites: an active old 2G swap was replaced (new `/tmp/swapfile` first, then old removed); 16G was capped to 8G; with 6.2G free an 8G request warned and changed nothing; a symlink at the path was refused and its target untouched; `0` removed the file. Filling `/tmp` completely broke a test sprite for good (`Storage not ready`) |
| Per-repo secrets (`repos/<owner>/<repo>.secrets`) | Local harness: URL forms (https, `git@`, trailing slash, bare `github.com/x/y`) give `owner/repo`; `..` and junk give nothing; case-insensitive match; precedence global < repo < name; a repo's `GITHUB_TOKEN` becomes the token; another repo doesn't see the file. On a sprite: `create` (repo from the URL) and `sync` (repo from the checkout's `origin`) both applied the repo file, and a `<name>.secrets` still overrode it |
| `DOTFILES_TOKEN` (2026-11-04) | Native: stored in `/opt/codespace/secrets`, absent from `~/.codespace-secrets`. With a stand-in `git`, the clone got `DOTFILES_TOKEN`, and `GH_TOKEN` once it was removed. Devcontainer (`vscode-remote-try-node`): the sprite fetched the dotfiles, the container's `~/dotfiles` came from `/mnt/codespace-dotfiles`, and the container has `GH_TOKEN` but not `DOTFILES_TOKEN`. Untested: a real private dotfiles repo with a real PAT, which needs the user's tokens |
| Token names (2026-11-14) | Local harness: each row of the precedence table, including an environment `GH_TOKEN` dropped against a secrets-file `GITHUB_TOKEN`, an empty secrets value falling through, and both names from a secrets file both passed. Credential helper: `GH_TOKEN`, else `GITHUB_TOKEN`, else nothing (no prompt). On a sprite with only an environment `GITHUB_TOKEN`: the shell has `GITHUB_TOKEN` and no `GH_TOKEN`, git's helper returns it, and `gh auth status` reports `(GITHUB_TOKEN)` |
| `init.defaultBranch main` at system level (2026-12-15) | On a sprite: `git config --system` gives `main`, and `git init` with an empty `$HOME` starts on `main`. The sprite image's own `~/.gitconfig` also sets it, which hides the system value from a plain `git config --get` |
| Dotfiles leftovers cleanup (2026-12-15, user's two sprites) | After removing `~/.config/git/local`, the two symlinks and `~/dotfiles`, then `sync`: `commit.gpgsign`, `init.defaultBranch` and identity all come from `/etc/gitconfig`, no `DOTFILES_*` left in the sprite config, and only `GITHUB_TOKEN` in the shell |
| `.claude/settings.json` deny rules | A `Read` of a nonexistent file under each denied directory is refused by the permission settings |
| `FLY_API_TOKEN` for `fly sprite` (2026-12-26) | The token set in this Codespace is refused (see Start here). A macaroon from `fly tokens create`, or a `SPRITE_TOKEN`, has not been tried |
| **Sprites 2 (2026-12-26, `cs-probe-v2`)** | Everything above was on Sprites 1; rows below are the re-checks and new results |
| flyctl with `SPRITE_TOKEN` | `list`, `create`, `exec` with `--file` and `--no-stdin`, `checkpoint create`, `config`/`config update`, `suspend`, `stop --cold` all work from the script. `list --json` keeps the `.sprites[].name/status/url/url_settings.auth` shape. Stdout of `exec` is clean (upload notices go to stderr) |
| Idle timeout | 2m: suspended at 2:00 after the last exec, a clock service confirmed it, woke in about 2 s with processes intact. `never` (`--no-auto-idle`): stayed up past the timeout. `sync` switches between them and `status` shows it. `0`, `5x`, `25h` and `MAX_RAM_GB=40` are refused |
| `sleep` | `fly sprite suspend`: `suspended` 3 s later |
| Native `create` | 21 s on an existing sprite (code-server install included) |
| Devcontainer `create` | 55 s with the default image, using systemd's docker with the socket group drop-in, with `sprite` **not** in the docker group. Container user `vscode` is uid 1001; token and git identity present in `shell` |
| Mode switches | native → devcontainer → native → devcontainer, each ending with the right listener on `:8080` after the `register_editor_service` fix |
| Cold start, devcontainer | `fly sprite stop --cold`, then an exec: docker up via systemd, editor (socat to the container) answering about 10 s after boot |
| Memory | 8 GiB shows about 0.7 GiB available until used, but a 4 GiB allocation succeeded (balloon) |
| Secrets in one folder (2026-12-26) | Local harness with a stub `fly`: the old layout in both config dirs moved into `secrets/` (dirs 700, files 600); merge order global/local within all < owners < repos < name; owner and repo matched case-insensitively; another owner's file not applied; a parked old file with an existing `secrets/all` kept with a warning; an interrupted move resumed; `all`/`owners`/`repos` refused as names. Not yet run against the user's real files |
| shellcheck | Clean on both scripts |

---

## Not yet tested

Built from documentation or reasoning only. Treat these as unproven:

- **A devcontainer-mode codespace opened in a browser.** Only native mode
  (`cs-scratch`) was opened. The devcontainer editor was checked with
  `curl /healthz` on the sprite.
- **Dotfiles with a real private repo.** The user's `AnimMouse/dotfiles-codespaces`
  is GitHub Codespaces only since 2026-12-15 (its README) and must not be set
  here. Sprites-Codespaces sets identity, signing, git auth and
  `init.defaultBranch` itself, so no dotfiles are needed for any of that.
- **A private repo clone and `git push` with a real token.** Every test used
  the Codespace's repo-scoped `gh` token against public repos. The credential
  helper was only checked for being configured.
- **Commit signing with `SIGNING_KEY`.** Signing through `SSH_KEY` is
  verified in both modes, and the uid 1001 mapping the container needs has
  been observed. The `SIGNING_KEY` path itself (a passphrase-less key copied
  to the sprite) has not been run.
- **`ssh-auth` in a real terminal.** It was only driven through `script` with
  piped input. Untested there: Ctrl-C at the prompt (it should reach the
  remote `ssh-add` as a raw `^C`, and the local trap also cleans up), and
  `sprite exec --tty` from Git Bash on Windows (mintty is not a native
  console, which some CLIs need `winpty` for).
- **The Sprites 2 container watchdog.** After `docker stop` the editor did
  not heal within 60 s, but a stale native code-server was holding `:8080`
  at the time (since fixed). Re-test: stop the container, expect the editor
  back within seconds.
- **`ssh-auth` and `SSH_KEY` on Sprites 2**: the root-owned upload fix is in
  `ssh-auth`, but not run. After a cold start the agent should come back
  empty, with `status` saying `locked`.
- **An open browser tab keeping a Sprites 2 sprite awake**, and the
  countdown starting when it closes. Only execs were measured.
- **`MAX_CPUS`/`MAX_RAM_GB` at `create`** on a new sprite (only `config
  update` on an existing one was run), and over 16 GiB.
- **A real key pushing over SSH**, as opposed to getting past host-key
  checking.
- **`CODE_SERVER_VERSION`, `DEFAULT_IMAGE`, `SPRITE_ORG`.** (Per-codespace and
  per-repo secrets are now tested, as are `TIMEZONE` and `DEFAULT_MODE` in real use.)
- **`sleep` after a real tab is closed:** whether the proxy keeps a pooled
  connection open, which would make the open-tab warning fire falsely.
- **Port forwarding through `<url>/proxy/<port>/`** and `fly sprite proxy`.
- **`open` and `rm`** (`rm` relies on `fly sprite destroy`'s own prompt).
- **The local CLI on Git Bash for Windows, or on macOS.** It was only run on
  Linux. Watch for `column` (possibly missing in Git Bash), `jq` (not bundled
  with Git for Windows), `stat -c` versus `stat -f`, and `readlink -f`.
- **docker-in-docker inside a devcontainer on a sprite.** The sibling repo hit
  missing legacy iptables tables on its 6.18 kernel. Sprites 2 run
  6.1.189-s2, which has not been checked.

---

## Suggested next steps

1. Open a Sprites 2 codespace in the browser: check the idle countdown starts
   when the tab closes, and the container watchdog.
2. Create a codespace for one real private repo with a `devcontainer.json`
   and the user's real repo-scoped PAT, with `SSH_KEY` and `ssh-auth`. That
   covers most of the untested list at once.
3. Run the local CLI from Git Bash on the Windows PC and fix whatever breaks.
4. Consider a `gc` like the sibling repo's, for codespaces unused for 30 days.
   `last_running_at` from `fly sprite list --json` would be the clock.
