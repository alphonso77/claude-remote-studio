# Setup checklist

Go through this once on a new machine, and again (the last two sections) whenever you want to confirm the setup is healthy. It takes about 45 minutes the first time. Copy it into an issue or a note if you want to tick the boxes as you go.

Do every step in Terminal **on the Mac itself**, at its screen or over Screen Sharing. Some sign-ins open a browser on that machine.

## 1. Claude Code

- [ ] **Install Claude Code** (the native installer keeps itself updated and needs no Node):
  ```sh
  curl -fsSL https://claude.ai/install.sh | bash
  grep -q '.local/bin' ~/.zshrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
  exec zsh
  claude --version
  ```
- [ ] **Sign in with your claude.ai subscription**, not an API key. Remote Control only works with a subscription login.
  ```sh
  claude auth login
  claude doctor
  ```
- [ ] **Make sure nothing routes Claude Code away from Anthropic.** Both lines should print `clean`:
  ```sh
  env | grep -E '^(ANTHROPIC_|CLAUDE_CODE_USE_|CLAUDE_CODE_DISABLE_NONESSENTIAL|DISABLE_GROWTHBOOK)' || echo "env: clean"
  grep -nE 'ANTHROPIC_|apiKeyHelper|CLAUDE_CODE_DISABLE_NONESSENTIAL|DISABLE_GROWTHBOOK' ~/.claude/settings.json 2>/dev/null || echo "settings: clean"
  ```
  The last two variables turn off feature-flag fetching, which Remote Control needs. If you have a command that points `ANTHROPIC_BASE_URL` at Ollama (a "claude-local" style alias), that's fine to keep, but it can't be used for Remote Control sessions.

- [ ] **On a Team or Enterprise plan:** an Owner has turned on Remote Control in Claude Code admin settings.
- [ ] **The Mac won't sleep.** Remote Control can't serve sessions while it sleeps. In System Settings → Energy, turn on "Prevent automatic sleeping when the display is off", then check that this prints `0`:
  ```sh
  pmset -g | awk '$1=="sleep"{print $2}'
  ```

## 2. Your repo and tools

- [ ] **GitHub CLI**, so sessions can push and open PRs from your phone:
  ```sh
  brew install gh
  gh auth login        # GitHub.com, HTTPS, yes to authenticating Git
  gh auth status
  ```
- [ ] **Any other CLIs your sessions will need** (issue tracker, cloud provider), installed and signed in now. You can't complete a browser sign-in from your phone.
- [ ] **Your project repo is cloned** on this machine, with dependencies installed and any local env files it needs to run its tests.
- [ ] **Start from a clean, pushed tree**, so anything done remotely is easy to review or roll back:
  ```sh
  cd ~/code/my-project && git status -sb && git push
  ```

## 3. The local model (optional)

- [ ] **Ollama is up and has a model:**
  ```sh
  curl -sf http://localhost:11434/api/tags >/dev/null && echo "ollama: up" || echo "ollama: NOT running"
  ollama list
  ```
  A mid-size instruct or coder model is the sweet spot. Set `ASK_LOCAL_MODEL` if you don't want the default in `bin/ask-local`.
- [ ] **Optional: keep the model loaded across reboots.** `OLLAMA_KEEP_ALIVE=-1` keeps a model in memory only after something has used it, so after a reboot the first request waits while it loads (a minute or more for a large model). `ollama-warm` loads it at login instead:
  ```sh
  cp config/ollama-warm.env.example ~/.config/ollama-warm.env   # then list your models in it
  cp launchd/com.example.ollama-warm.plist ~/Library/LaunchAgents/com.you.ollama-warm.plist   # rename the label inside too
  launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.you.ollama-warm.plist   # runs it now as well
  ```
  The listed models then stay in memory, so make sure they fit next to everything else. Once the settings file exists, `rc-doctor` fails when a listed model isn't loaded.
- [ ] **`ask-local` works:**
  ```sh
  ask-local "Reply with one word: ready"
  echo "jon smith, JSmith@example.com, (555) 555-0142" | ask-local "Normalize this contact to JSON with first, last, email, phone. Output only JSON."
  ```
  The first call can take a while as the model loads.
- [ ] **Claude knows when to use it.** Add this line to `~/.claude/CLAUDE.md`, then edit the snippet's examples to suit your work:
  ```
  @~/code/claude-remote-studio/claude-md/local-model.md
  ```

## 4. This repo

- [ ] **Clone and install:**
  ```sh
  git clone https://github.com/alphonso77/claude-remote-studio ~/code/claude-remote-studio
  ~/code/claude-remote-studio/install.sh
  ```
- [ ] **Configure `rc-loop`:**
  ```sh
  mkdir -p ~/.config
  cp ~/code/claude-remote-studio/config/rc-loop.env.example ~/.config/rc-loop.env
  $EDITOR ~/.config/rc-loop.env      # RC_REPO, RC_NAME
  ```
  Point `RC_REPO` at a git repository, not your home folder: worktree mode needs a git repo, and starting in your home folder can bring up the folder-trust question on every start.
  ```sh
  rc-doctor   # expect failures for the server and tmux until step 6
  ```
- [ ] **tmux is installed:** `command -v tmux || brew install tmux`

## 5. One-time session settings

- [ ] Start a normal session in your repo (`cd ~/code/my-project && claude`) and say yes if it asks to trust the folder.
- [ ] `/config`: turn on **Push when actions required** and **Push when Claude decides**.
- [ ] `/permissions`: add an allow rule `Bash(~/.local/bin/ask-local:*)` (optional; otherwise approve from the phone each time).
- [ ] `/exit`.

## Optional: a browser for smoke tests (Claude in Chrome)

Only if sessions on this Mac should drive a browser, for example a smoke-test session.

- [ ] **A supported browser with the extension:** Chrome, Edge, or a Chromium browser such as Brave. Install the [Claude extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) and sign in to the same claude.ai account and organization as Claude Code. Sign in to the sites you'll test, too.
- [ ] **Connect it once, on the Mac's screen:** run `claude --chrome`, then `/chrome`. Expect `Extension: Installed`. If it isn't detected, restart the browser: it reads Claude Code's connection file only at startup.
- [ ] **Pick this Mac's browser.** `/chrome` can also list browsers on your other machines (we saw this; see [known issues](known-issues.md#claude-in-chrome-the-browser-list-covers-your-whole-account)), under generic names. Choose the one that connected just now (**Select browser…**), ask Claude to open a tab, and check it appears on this Mac.
- [ ] **Leave the browser running.** Claude Code doesn't start it.
- [ ] **Turn Chrome on for the server's sessions:** add `RC_CHROME=1` to `~/.config/rc-loop.env`. Sessions started by the server have Chrome off without it. `rc-doctor` then also checks the connection file and that a browser is running.

## Optional: let a hosted app use the local model (Ollama tunnel)

Only if an app you host elsewhere calls this Mac's model. Sessions on the Mac don't need it.

- [ ] **Set up the tunnel and its launch agent** with the steps in [Ollama tunnel](ollama-tunnel.md#set-up). Set the printed `Authorization` value on your host.
- [ ] **`rc-doctor` shows the three tunnel checks as `ok`**, including "tunnel asks for credentials".
- [ ] **Decide where Ollama listens.** The tunnel only needs `127.0.0.1`. If Ollama's own launch agent sets `OLLAMA_HOST=0.0.0.0:11434`, the model is also open to your home network without a password. Keep it on `127.0.0.1` unless something on your network needs it. (The fratellisoftware repo records this choice as its ADR-0008, under `docs/adr/`.)

## Optional: come back by itself after a reboot

- [ ] **Install the `rc-loop` launch agent**, so the server starts at every login (tested 2026-10-26):
  ```sh
  sed 's/com\.example\./com.yourname./' ~/code/claude-remote-studio/launchd/com.example.rc-loop.plist \
    > ~/Library/LaunchAgents/com.yourname.rc-loop.plist
  ```
  Don't load it now: it runs at the next login. Loaded before step 6, it would create the `rc` session itself 20 seconds later, and step 6's `tmux new -s rc` would then fail with `duplicate session`. If `tmux ls` already lists `rc` when you reach step 6 (after a logout or a reboot), attach to it instead of creating it. Once step 6 is done, loading it (`launchctl bootstrap gui/$(id -u) <that file>`) is harmless: it sees the `rc` session and does nothing.
- [ ] **Turn on "Start up automatically after a power failure"** (System Settings → Energy, or `sudo pmset -a autorestart 1`).
- [ ] **For recovering remotely with FileVault on:** turn on Remote Login and Screen Sharing (System Settings → General → Sharing). The [operator guide](operator-guide.md#after-a-reboot-or-power-loss) has the steps.
- [ ] **To do that from away from home:** set up [remote access](remote-access.md) with Tailscale, including the subnet router for the FileVault prompt.

## 6. Start the server

- [ ] **Start it inside tmux, from the Mac's own Terminal:**
  ```sh
  tmux new -s rc -n server
  rc-loop            # inside the tmux window
  ```
  Answer `y` to `Enable Remote Control?`. `rc-loop` passes `--spawn` for you, so you won't be asked for a spawn mode.
- [ ] **Wait for `Connected`** and your session name in the list.
- [ ] **Detach:** `Ctrl+B`, then `D`. You can close the Terminal window now.

## 7. Test from your phone

Turn **Wi-Fi off** on the phone first, so you're testing the same path you'll use away from home.

- [ ] Claude app → **Code** → your session name. It should show the computer icon with a green dot.
- [ ] Send:
  > Quick check: run ~/.local/bin/ask-local "Reply with one word: ready" and tell me exactly what came back. Then tell me which git branch this repo is on.

  You should get a permission push (unless you allowed `ask-local`), then `ready` and the branch.
- [ ] **Start a second session** from the Code tab, choosing this machine. Send it anything, then `/clear`. That's your escape hatch for when a session's context gets too full.

## 8. Is it running as expected?

Run this any time, on the Mac or over SSH:

```sh
rc-doctor
```

For a script or a status poller, `rc-doctor --json` prints the same checks as a JSON array of `{group, level, text}` (group: `install`, `remote-control`, `chrome`, `ollama` or `tunnel`; level: `ok`, `fail` or `note`), and `--no-fetch` skips the `git fetch` before "clone is at origin/main", comparing with the last-fetched `origin/main` instead. The exit status is the same either way: non-zero when any check fails.

- [ ] Every line says `ok` (`note` lines are informational, for example when you don't use Ollama). With the tunnel set up, that includes "tunnel asks for credentials". A `FAIL` saying the tunnel answered without credentials means anyone can use the model: stop the tunnel (`launchctl bootout gui/$(id -u)/<label>`) and see [Ollama tunnel](ollama-tunnel.md).
- [ ] Including "claude was signed in when rc-loop last started the server" and "server isn't restarting repeatedly". The sign-in can lapse while the Mac sits unused (see [known issues](known-issues.md#the-sign-in-can-lapse-and-nothing-says-so)), so run `rc-doctor` now and then, not only after a restart.
- [ ] In the `rc` tmux window (`tmux attach -t '=rc:=server'`), the top line says **Connected**, and the capacity count matches the number of sessions you expect.
- [ ] The phone shows your sessions with a green dot.

If something's off, see the [operator guide](operator-guide.md) and [known issues](known-issues.md).
