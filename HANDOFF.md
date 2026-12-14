# HANDOFF

Sprites-Codespaces was built and tested in one session from a **GitHub
Codespace** against org `isak-fire-protection` on api.sprites.dev. Read
`CLAUDE.md` first: it holds the design and the gotcha list. This file covers
where things stand and what has not been proven yet.

---

## Where things stand

| | |
|---|---|
| First commit | `5f2ea38`: `sprite-codespace`, `sprite/codespace`, README, config.example |
| Live sprites | `cs-scratch`, an empty native-mode codespace, confirmed working in the user's browser. Test sprites `cs-proto`, `cs-hello-world` and `cs-vscode-remote-try-python` were destroyed |
| Versions seen | code-server 4.141.0, `@devcontainers/cli` 0.89.0, sprite env 0.0.2-beta.8, Node 24.18.0 on the sprite |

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
| GitHub token precedence | Local harness only: `stage_secrets` with fake tokens and a fake `gh`, for every rung, empty values, the Codespace warning and no token at all. The sprite side is unchanged and receives the same `KEY=value` lines as before; not yet run against a sprite |
| First real use (`cs-ipm-simplified`, 2026-10-26) | Showed three bugs, all fixed and re-tested on a throwaway sprite: commits authored as `Sprite` (the image's `~/.gitconfig`), the private dotfiles clone missing its token, and the install-command typo passing silently. The fourth problem was the config itself: a passphrase-protected key was set as `SIGNING_KEY` instead of `SSH_KEY` |
| `IDLE_TIMEOUT` (native, set to 3m) | One editor request, then no traffic: the task was renewed each minute, the sprite stayed up the full 3 minutes (a clock service showed no gap), then was released and paused within 10 s. `status` shows the timer. `0` removes the service and the task, and an invalid value warns and uses 30m |
| `sleep` (default 30m timeout) | Editor active, task held → `sleep` → task released, and a clock service showed the pause 53–63 s after the command ended. `status`: "put to sleep 2m ago". One editor request re-armed it (task held, "last active 1m ago"). The open-connection warning shows with a socket held on `:8080` and not without. Untested: whether a real browser tab, once closed, leaves a pooled proxy connection behind that would trigger the warning falsely |
| `SWAP_SIZE` on `/tmp` (2026-10-28) | Moved off the network disk `/var/lib/docker` after instability. On throwaway sprites: an active old 2G swap was replaced (new `/tmp/swapfile` first, then old removed); 16G was capped to 8G; with 6.2G free an 8G request warned and changed nothing; a symlink at the path was refused and its target untouched; `0` removed the file. Filling `/tmp` completely broke a test sprite for good (`Storage not ready`) |
| Per-repo secrets (`repos/<owner>/<repo>.secrets`) | Local harness: URL forms (https, `git@`, trailing slash, bare `github.com/x/y`) give `owner/repo`; `..` and junk give nothing; case-insensitive match; precedence global < repo < name; a repo's `GITHUB_TOKEN` becomes the token; another repo doesn't see the file. On a sprite: `create` (repo from the URL) and `sync` (repo from the checkout's `origin`) both applied the repo file, and a `<name>.secrets` still overrode it |
| `DOTFILES_TOKEN` (2026-11-04) | Native: stored in `/opt/codespace/secrets`, absent from `~/.codespace-secrets`. With a stand-in `git`, the clone got `DOTFILES_TOKEN`, and `GH_TOKEN` once it was removed. Devcontainer (`vscode-remote-try-node`): the sprite fetched the dotfiles, the container's `~/dotfiles` came from `/mnt/codespace-dotfiles`, and the container has `GH_TOKEN` but not `DOTFILES_TOKEN`. Untested: a real private dotfiles repo with a real PAT, which needs the user's tokens |
| Token names (2026-11-14) | Local harness: each row of the precedence table, including an environment `GH_TOKEN` dropped against a secrets-file `GITHUB_TOKEN`, an empty secrets value falling through, and both names from a secrets file both passed. Credential helper: `GH_TOKEN`, else `GITHUB_TOKEN`, else nothing (no prompt). On a sprite with only an environment `GITHUB_TOKEN`: the shell has `GITHUB_TOKEN` and no `GH_TOKEN`, git's helper returns it, and `gh auth status` reports `(GITHUB_TOKEN)` |
| `init.defaultBranch main` at system level (2026-12-15) | On a sprite: `git config --system` gives `main`, and `git init` with an empty `$HOME` starts on `main`. The sprite image's own `~/.gitconfig` also sets it, which hides the system value from a plain `git config --get` |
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
- **The agent across a real sprite reboot.** It is expected to come back
  empty, with `status` saying `locked`. Not observed, because no real reboot
  has been seen yet.
- **A real key pushing over SSH**, as opposed to getting past host-key
  checking.
- **`CODE_SERVER_VERSION`, `DEFAULT_IMAGE`, `SPRITE_ORG`.** (Per-codespace and
  per-repo secrets are now tested, as are `TIMEZONE` and `DEFAULT_MODE` in real use.)
- **A real sprite reboot.** `cold` turned out to be a suspend, so the
  boot-time service restart (dockerd, then editor, then `devcontainer up` on a
  stopped container) was only simulated with `docker stop` plus a service
  restart.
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

1. Put a broad `GITHUB_TOKEN` and the dotfiles secrets in
   `~/.config/sprite-codespace/secrets`, set `DOTFILES_REPOSITORY`, and create
   a codespace for one real private repo with a `devcontainer.json`. That
   covers most of the untested list at once.
2. Run the local CLI from Git Bash on the Windows PC and fix whatever breaks.
3. Check `IDLE_TIMEOUT` with a real browser tab: the tab's websocket should
   keep the heartbeat beating, so `status` shows "last active 0m ago" while it
   is open and counts up after it is closed. Not yet tested: a real tab
   (activity was simulated with a single request), devcontainer mode (the
   same `/healthz`, through socat), and a full 30-minute run.
4. Consider a `gc` like the sibling repo's, for codespaces unused for 30 days.
   Checkpoints and `last_running_at` from `sprite --json list` would be the
   clock.
