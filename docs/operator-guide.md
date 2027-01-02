# Operator guide

What you'll see on the Mac's screen, what each part does, and what to do (and not do) with it. The behavior described for `claude remote-control` comes from Anthropic's [Remote Control docs](https://code.claude.com/docs/en/remote-control) unless marked as observed here.

## The screen

When you look at the Mac (at its screen or over Screen Sharing), Terminal usually has a few tabs. Two kinds matter:

**The `rc` tab: the server.** The tab title says `tmux new -s rc -n server` (or `tmux attach -t '=rc:=server'`), and a green tmux status bar at the bottom reads `[rc] 0:server*`. This is the one that keeps your phone sessions alive. It shows something like:

```
✔︎ Connected · my-project
  Capacity: 3/32 · New sessions will be created in an isolated worktree
  My project on Studio
  Code reviews
  Hello

Continue coding in the Claude mobile app or https://claude.ai/code?environment=env_…
space to show QR code · w to toggle spawn mode
```

| Line | Meaning |
|---|---|
| `Connected · my-project` | The server can reach Anthropic and is serving this repo. |
| `Capacity: 3/32` | 3 sessions open, out of a maximum of 32 (`--capacity` changes it). |
| `New sessions will be created in an isolated worktree` | Spawn mode is `worktree`: each session you start from the phone gets its own git worktree, so sessions can't overwrite each other's files. The first session (the one the server pre-creates) works in the repo folder itself. |
| The list of names | The sessions this server is serving. See [known issues](known-issues.md#renamed-sessions-keep-their-old-name-in-some-views): renames may not show here. |
| The `env_…` URL | Opens this machine's environment at claude.ai/code. It only works for your account, but don't post it publicly. |

**Other tabs: ordinary Claude Code sessions.** A tab titled `claude` or `claude --resume <id>` is a normal interactive session, such as one you used to set things up. It isn't part of the server. You can `/exit` it at any time and bring it back later with `claude --resume`.

The menu bar may say **Locked**. That's fine. The server keeps running while the screen is locked.

## Keys in the `rc` window

| Key | Effect | Use it? |
|---|---|---|
| `space` | Show or hide a QR code that opens the session on your phone. | Freely. |
| `w` | Switch spawn mode between `worktree` and `same-dir` for **new** sessions. | Avoid unless you mean it. In `same-dir`, parallel sessions edit the same files. `rc-loop` sets the mode again on its next restart. |
| `Ctrl+C` | Stops the server. Your phone sessions stop responding. If the `Restarting in 30s` line appears, press it again to stop the loop. | Only to stop or restart on purpose. |
| `Ctrl+B`, then `D` | Detach: hide the tmux window and leave everything running. | This is the normal way to "leave". |

Closing the Terminal tab or window, or quitting Terminal, only disconnects your view. tmux keeps the server running.

## Everyday tasks

**Look at the server over SSH** (from away from home, too, with [remote access](remote-access.md) set up):

```sh
ssh <you>@<mac>.local
/opt/homebrew/bin/tmux attach -t '=rc:=server'   # Ctrl+B then D to leave
# or, without attaching:
/opt/homebrew/bin/tmux capture-pane -p -t '=rc:=server' | tail -20
rc-doctor
```

To watch the Mac from another Mac without logging in, [infra-status](https://github.com/alphonso77/infra-status) runs `rc-doctor --json --no-fetch` over SSH and puts the result in a menu-bar icon.

Use the full tmux path in a one-line `ssh host '…'` command, because Homebrew isn't on the PATH there.

<a id="before-a-planned-restart"></a>**Before a planned restart:** record what you'd need to bring sessions back:
- each session's ID: open it at claude.ai/code and copy the part of the URL between `/code/` and any `?`;
- for sessions started from the phone, their worktree folder (`git worktree list`; the folder name contains the same ID) and the commit it's on (the second column of `git worktree list`). Stopping the server can delete a session's worktree and branch (observed 2026-10-27), and you need the commit to recreate them.

Pick a moment when no session is mid-task, and warn any lead session that coordinates the others: it gets interrupted too.

**Restart the server on purpose** (picks up a changed `rc-loop` or config):

1. Attach to `rc`, press `Ctrl+C` until you're at a shell prompt: once stops the server, and again stops `rc-loop` while it waits to restart it.
2. Run `rc-loop`.
3. Detach.

Over SSH, without attaching, the same thing is:

```sh
tmux send-keys -t '=rc:=server' C-c; sleep 5   # stops the server; rc-loop prints "Restarting in 30s"
tmux send-keys -t '=rc:=server' C-c            # stops rc-loop while it waits
tmux send-keys -t '=rc:=server' rc-loop Enter
```

Wait those few seconds (observed 2026-11-28): the server takes a moment to exit, and a second `Ctrl+C` sent while it's still shutting down reaches the server rather than `rc-loop`, so the loop starts a new server. Check the window (`tmux capture-pane -p -t '=rc:=server' | tail -3`) shows a prompt before the last line. Each restart counts toward `rc-doctor`'s "started more than three times in the last hour" check, so expect that `FAIL` for an hour after several test restarts.

`Ctrl+C` leaves a prompt because the server's window, named `server`, is an ordinary shell with `rc-loop` typed into it. Target it by its exact name, `'=rc:=server'`: each `=` asks tmux for an exact match (of the session, then of the window), and the quotes stop zsh from replacing a word that starts with `=` with a command's path. A plain `-t rc` means whichever window of `rc` was used last, which after opening a window for `--session-id` or a sign-in is the wrong one; without the `=`s, `rc` also matches a session named `rc-something` and `server` a window named `server2` (observed 2026-11-28 on a test tmux server). **Set up before 2026-11-28?** Your server's window is probably named `zsh`. Copy the launch agent again (see the [setup checklist](setup-checklist.md#optional-come-back-by-itself-after-a-reboot)) and rename the window once: `tmux rename-window -t '=rc:0' server`. `rc-doctor` fails until there's a window named `server`.

Do this in the existing `rc` pane rather than a new SSH shell. That pane descends from a Terminal opened on the Mac's own screen. A fresh SSH shell won't work: Claude Code reports "Not logged in" over SSH (see [known issues](known-issues.md)). Don't do this from a session the server is serving: stopping the server ends that session too. In our test, only the session the server started with came back. Sessions started from the phone had to be brought back one at a time (next item), and in a later restart one of them lost its worktree folder and branch, so record each one's commit first ([above](#before-a-planned-restart)).

**Bring back a session that didn't return:** open a new tmux window (`Ctrl+B`, then `C`), `cd` into that session's worktree folder, and run `claude remote-control --session-id <id>`. The [known issues](known-issues.md#which-sessions-come-back-after-a-restart) page shows how to find the ID and the folder. It runs as its own single-session process in that window. Running it in the main repo folder fails, because only one server can run per folder.

If the worktree folder is gone (stopping the server deleted one with no uncommitted changes, and its branch, on 2026-10-27), recreate both at the commit you recorded before running `--session-id`:

```sh
cd ~/code/my-project
git worktree add -b worktree-bridge-cse_<…> .claude/worktrees/bridge-cse_<…> <commit>
```

<a id="signing-in-again"></a>**Signing in again:** don't run `/login` over SSH. It wrote the sign-in to `~/.claude/.credentials.json`, a plain-text file (observed 2026-10-27); presumably because the keychain can't be used over SSH (see [known issues](known-issues.md#credentials-stored-in-the-keychain-dont-work-over-ssh)). Sign in from a new window of the `rc` tmux session (`Ctrl+B`, then `C`), which can use the keychain, or from the phone. A running server picks up the new sign-in at its next retry, up to about 20 minutes later, and keeps its sessions (observed 2026-12-26), so run `rc-doctor` before deciding to restart it. If a `/login` over SSH already happened, we delete that file once the SSH shell that ran it is closed. What deleting it does to a server already running is untested.

**A phone session stopped responding:** send it another message. In server mode, a crashed session is served again when you message it; no restart needed.

**No green dot on the phone:** probably a network problem at home. If the Mac was offline for more than about 10 minutes, the server gave up and exited, and `rc-loop` restarts it 30 seconds later. Give it a couple of minutes after the network is back. Whether your existing sessions come back after that kind of exit is untested; you may need to start new ones from the Code tab (see [known issues](known-issues.md)).

**Context getting full in a session:** `/context` shows how full it is, `/compact` summarizes and continues, `/clear` starts fresh, or start a new session from the Code tab. These, plus `/model`, `/effort`, `/rename`, `/usage` and `/config key=value`, work from the phone. `/resume` and `/plugin` only work in the Mac's terminal.

<a id="stand-down-a-session"></a>**Stand down a session** (its work is done, or another session or machine takes over its role). An idle session uses almost no CPU but keeps holding memory. On our Mac, each session process held about 450–600 MB, and the server about 180 MB. It also leaves a git worktree on disk, plus any dev servers it started.

1. **Wrap up its work.** It commits and pushes, stops any dev servers or previews it started, and tells you its worktree folder.
2. **Hand off** if another session takes over the role. Have it send its handoff (role, open items, branches, anything in flight) **as a message** to the successor, or put it somewhere both can read, such as an issue tracker or the repo. Claude Code's memory files are per machine, so a handoff saved in one machine's memory folder isn't visible from the other. Wait for the successor to confirm it has the handoff.
3. **Archive it**, from the Claude app or claude.ai/code. The server stops the session's process and then either removes its worktree and branch, or keeps them (observed 2026-12-31 on Claude Code 2.1.358, archiving from the iPhone app; details in [known issues](known-issues.md#archiving-a-session)). It removes them only when the worktree has no uncommitted changes and no commits the server counts as the session's own. A session that worked on its own branch keeps its worktree, even after that branch has merged.
   - Don't kill the process by its PID instead. The docs say the server serves a crashed session again when it's next messaged, so a peer messaging it would bring it back.
4. **Check that it's gone.** On the Mac:
   ```sh
   pgrep -afl -P "$(pgrep -d, -f '^claude remote-control')"
   ```
   This lists the processes of every session the server is serving; each command line contains its `cse_…` session ID (observed, including the server's own session). The archived session's ID should no longer appear. The `-a` matters when a session runs this: macOS `pgrep` otherwise leaves out its own ancestors, which include that session's process.
5. **Remove what the server kept.** `rc-worktrees` lists the server's worktrees and says which are safe to remove: the session was archived (by the server's own log), nothing is running in it, it has no uncommitted changes, and its commit is merged. `rc-worktrees --prune` removes those, and their branches when the branches are merged too (never a branch named like a base, such as `main`). Pass `--base origin/<branch>` if your work merges into a branch other than the default one. A worktree holding git-ignored files (`node_modules`, a `.env`, build output) is kept unless you add `--ignored`, because removing it deletes them. A session whose process had already failed when it was archived shows as "not archived": the server logs no archive for it (see [known issues](known-issues.md#archiving-a-session)). Check it's archived in the app, then remove it by hand (`git worktree unlock` first if it's locked). Do this last: a session whose worktree is gone can't be brought back with `--session-id`.

The server's own session (the `--name` one) stands down the same way. The server keeps running, and whether it recreates that session at its next restart is untested.

To stand down the whole Mac but keep it available, exit the sessions and leave the server running: it costs little, and you can still start sessions from the phone. To stop it completely, see the next item.

**Stop everything** (back home, or for maintenance):

```sh
tmux attach -t '=rc:=server'   # Ctrl+C until you're at a prompt, then:
exit                           # or, from outside: tmux kill-session -t '=rc'
```

<a id="after-a-reboot-or-power-loss"></a>**After a reboot or power loss:**

1. **Unlock and log in.** With FileVault on, nothing runs until the disk is unlocked, and launch agents don't run until someone logs in to the desktop. Both can be done at the Mac's screen, or remotely (observed 2026-10-26):
   1. `ssh <you>@<mac>.local` and enter your **Mac password** at the `This system is locked` prompt. Your SSH key doesn't work at this stage. The Mac then boots to the login window, and SSH works normally a minute later.
   2. Log in through **Screen Sharing** (`vnc://<mac>.local`, or Finder → Go → Connect to Server…). Screen Sharing must already be on in System Settings → General → Sharing.

   Away from home, `<mac>.local` doesn't resolve: do both through a tailnet instead (see [remote access](remote-access.md#unlocking-after-a-power-loss-from-away)).

   If the Mac is off after a power cut, someone has to press the power button, unless "Start up automatically after a power failure" is on (System Settings → Energy, or `sudo pmset -a autorestart 1`).
2. **Wait about a minute.** With the launch agents installed (`launchd/`), Ollama, the [Ollama tunnel](ollama-tunnel.md) and the server start by themselves, and `ollama-warm` (if installed) loads the models: the `rc-loop` agent starts the `rc` tmux session 20 seconds after login, signed in. Check with `tmux ls` and `tmux capture-pane -p -t '=rc:=server' | tail`. Without the `rc-loop` agent, start the server yourself, either:
   - **at the Mac:** open Terminal and run `tmux new -s rc -n server`, then `rc-loop`, as in step 6 of the [setup checklist](setup-checklist.md); or
   - **over SSH, once step 1 is done:** have the Mac's Terminal start it, so Claude Code is signed in (see [known issues](known-issues.md#credentials-stored-in-the-keychain-dont-work-over-ssh)):
     ```sh
     cat > /tmp/start-rc.command <<'EOF'
     #!/bin/zsh
     export PATH="$HOME/.local/bin:/opt/homebrew/bin:$PATH"
     tmux has-session -t '=rc' 2>/dev/null || { tmux new-session -d -s rc -n server && tmux send-keys -t '=rc:=server' rc-loop Enter; }
     EOF
     chmod +x /tmp/start-rc.command && open -a Terminal /tmp/start-rc.command
     ```
     A Terminal window opens on the Mac's screen. You can close it once the server shows **Connected**: tmux keeps running.
3. **If `RC_CHROME=1`, check the browser.** macOS may reopen it at login; otherwise open it (`open -a "Brave Browser"`, or yours). Claude Code doesn't start it. While you're in Screen Sharing, look for a Claude prompt in the browser: after our restart it asked to name the Claude Code session and waited for **OK**.
4. **Run `rc-doctor`.** Every line should say `ok`. If it says Claude Code isn't signed in, sign in again (see [signing in again](#signing-in-again)); `rc-loop` starts the server within a minute after that.
5. **Expect only the server's own session back.** Sessions started from the phone won't return after a reboot. Start new ones from the Code tab, or bring one back with `--session-id` within about four hours (above). Over SSH, start it in a new window of the `rc` tmux session, which is signed in:
   ```sh
   tmux new-window -d -t '=rc:' -n <name> -c <worktree folder>
   tmux send-keys -t '=rc:=<name>' "claude remote-control --session-id <id>" Enter
   ```
