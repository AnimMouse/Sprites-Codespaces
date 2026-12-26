# HANDOFF

Sprites-Codespaces was built and tested from a **GitHub Codespace**, in one
long session (2026-10-22 to 2026-12-26), against org `isak-fire-protection` on
api.sprites.dev. Read `CLAUDE.md` first: it holds the design, the locked
decisions and the gotcha list. This file covers where things stand, how to
get access, what is open, and what has not been proven yet.

---

## Start here

1. **Get access to the sprites.** As of 2026-12-26, this Codespace has
   neither working route:
   - The standalone `sprite` CLI is **not installed** here any more.
   - `fly` (flyctl v0.5.42) is installed, and `fly sprite` is the same CLI
     (see the open thread below). But `FLY_API_TOKEN` is set to a token that
     sprites refuse: `fly sprite list` returns `401 Unauthorized`, and with
     `-o isak-fire-protection` it says *"the token in FLY_API_TOKEN can't be
     used by sprites commands. Set FLY_API_TOKEN to a macaroon token from
     'fly tokens create', or unset it to use your 'fly auth login' login."*

   Ask the user for one of: a Sprites token as `SPRITE_TOKEN` (recommended:
   `fly tokens create sprites --org isak-fire-protection --name-prefix cs-`,
   which works with both CLIs), a macaroon in `FLY_API_TOKEN`, or
   `! fly auth login` with `FLY_API_TOKEN` unset. Claude cannot read the
   stored token files itself (the auto-mode classifier blocks it, see
   `CLAUDE.md` §7).
2. **Don't read the user's config.** `.claude/settings.json` denies `Read` on
   `./.sprite-codespace/**` and `~/.config/sprite-codespace/**`, which hold
   secrets. Ask the user about its contents instead.
3. **Test on throwaway sprites** named `cs-*`, run `sync` as its own step
   before testing (see `CLAUDE.md` §8), and destroy them when done, **only
   after the user agrees**. Never `sync` the user's own codespaces without
   asking: it restarts the editor and cuts their terminal sessions, which
   may be running Claude Code.

---

## Where things stand

| | |
|---|---|
| HEAD | `3a047fa` on `main`, pushed. Main history rewritten once on the user's side (per-repo secrets is `2b563a7`, not the `6e5b5d5` first pushed) |
| User's sprites, last seen 2026-12-15 | `cs-ipm-simplified-1` and `cs-tend-1`, both native mode, both synced to `3a047fa`'s agent. The old dotfiles leftovers were removed from both (see `CLAUDE.md` §7). `cs-ipm-simplified-1`'s SSH key was **locked** at that point: commits there fail to sign until `ssh-auth ipm-simplified-1`. Not re-checked since: no access (above) |
| User's local config | `DOTFILES_REPOSITORY` removed. On 2026-12-15 `sync` warned that `.sprite-codespace/secrets` and `repos/Arkos-Technologies/tend.secrets` were readable by others; the user was told to `chmod 600` them |
| Versions seen | code-server 4.141.0 → 4.143.1, `@devcontainers/cli` 0.89.0, sprite env 0.0.2-beta.8 → 0.0.4, Node 24.18.0 on the sprite, flyctl 0.5.34 → 0.5.42 |

---

## Open thread: `fly sprite` support (not started)

Fly merged the Sprites CLI into flyctl in v0.5.20 ([changelog, 2026-12-02](https://fly.io/changelog/manage-sprites-from-the-fly-cli/)).
`fly sprite` is an alias of `fly sprites`. Nothing says the standalone `sprite`
binary is going away, so the plan is to support both:

- A config setting, `SPRITE_CLI=auto|sprite|fly`. `auto` uses `sprite` if it is
  installed, else `fly sprite`. The user has not yet said which `auto` should
  prefer; ask.
- One wrapper for every call. The flags used here are the same in both
  (`create --skip-console --label`, `exec -s --no-stdin --tty --file`,
  `checkpoint create --comment`, `destroy`, `-o`), **except `--json`**:
  `sprite --json list` versus `fly sprite list --json`. Before the
  subcommand, `fly` only prints usage. `destroy`'s skip-prompt flag also
  differs (`--force` versus `--yes`), but the script lets `destroy` ask.
- **To verify once there is access**, because the script depends on them:
  the shape of `fly sprite list --json` (`.sprites[].name/status/url/url_settings.auth`);
  that `exec` prints nothing extra on stdout (`push_files` reads the repo's
  `origin` from it); `--file` uploads; and `--tty` for `ssh-auth`.
- **Possibly simpler idle handling:** `fly sprite create --idle-timeout`
  ("how long the sprite stays running once idle, from 10s to 24h") and
  `fly sprite keep-awake`. If they do what they say, they could replace the
  `keepalive` service and its Tasks API loop. Untested; change only if the
  user wants it.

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
- **A real sprite reboot.** `cold` turned out to be a suspend, so the
  boot-time service restart (dockerd, then editor, then `devcontainer up` on a
  stopped container) was only simulated with `docker stop` plus a service
  restart. The ssh-agent is expected to come back empty after one, with
  `status` saying `locked`; not observed either.
- **A real key pushing over SSH**, as opposed to getting past host-key
  checking.
- **`CODE_SERVER_VERSION`, `DEFAULT_IMAGE`, `SPRITE_ORG`.** (Per-codespace and
  per-repo secrets are now tested, as are `TIMEZONE` and `DEFAULT_MODE` in real use.)
- **`IDLE_TIMEOUT` with a real browser tab**, devcontainer mode, and a full
  30-minute run. Activity was simulated with single requests.
- **`sleep` after a real tab is closed:** whether the proxy keeps a pooled
  connection open, which would make the open-tab warning fire falsely.
- **Port forwarding through `<url>/proxy/<port>/`** and `sprite proxy`.
- **`open` and `rm`** (`rm` relies on `sprite destroy`'s own prompt).
- **The local CLI on Git Bash for Windows, or on macOS.** It was only run on
  Linux. Watch for `column` (possibly missing in Git Bash), `jq` (not bundled
  with Git for Windows), `stat -c` versus `stat -f`, and `readlink -f`.
- **docker-in-docker inside a devcontainer on a sprite.** The sibling repo hit
  missing legacy iptables tables on its 6.18 kernel. Sprites run 6.12-fly,
  which has not been checked.

---

## Suggested next steps

1. Get access (Start here), then build `fly sprite` support (open thread
   above) and test it on a throwaway sprite.
2. Create a codespace for one real private repo with a `devcontainer.json`
   and the user's real repo-scoped PAT. That covers most of the untested list
   at once: a devcontainer editor in the browser, a private clone and push,
   and signing in the container. No dotfiles are needed (`CLAUDE.md` §2).
3. Run the local CLI from Git Bash on the Windows PC and fix whatever breaks.
4. Check `IDLE_TIMEOUT` with a real browser tab: the tab's websocket should
   keep the heartbeat beating, so `status` shows "last active 0m ago" while it
   is open and counts up after it is closed.
5. Consider a `gc` like the sibling repo's, for codespaces unused for 30 days.
   Checkpoints and `last_running_at` from `sprite --json list` would be the
   clock.
