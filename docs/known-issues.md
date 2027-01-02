# Known issues and open questions

Each item says what's been **observed** on our machine, what's **documented** by Anthropic, and what's still **unverified**. When an item gets resolved, update it here with the date and how, rather than deleting it.

## Renamed sessions keep their old name in some views

**Status:** open, cause unknown.

**Observed (2026-10-19):** renaming a Remote Control session from the Claude desktop app, either with `/rename <name>` or in the app's UI, doesn't change the name shown inside the session itself, or the name its peer sessions see.

**Documented:** the remote title is chosen in this order: the `--name` passed to `claude remote-control`, then a `/rename` title, then the latest message, then an auto-generated name. Anthropic's docs also say that renaming from claude.ai or the Claude app updates the local title shown in `claude --resume`.

**Unverified ideas:**
- `rc-loop` passes `--name`, which ranks above `/rename`. It may only apply to the session the server pre-creates, so test that session and an on-demand session separately.
- The list in the server's terminal window may be captured when each session starts and never refreshed.
- What peer sessions see may be the local session name rather than the remote title.

**To reproduce, record:** which session (pre-created or started from the phone), where you renamed it, and where the old name still shows (server window, `claude --resume` on the Mac, the peer list, the phone). If it reproduces with a minimal setup, report it upstream at [anthropics/claude-code](https://github.com/anthropics/claude-code/issues).

## The server showed Connected but stopped starting new sessions

**Status:** open, cause unknown. Seen once.

**Observed (2026-10-27):** the server's window showed **Connected**, but it stopped starting new sessions. The phone said to run `claude rc`, and prompts sent from the desktop app landed in an existing session. Restarting the server fixed it.

Two things happened shortly before. Either may be related, or neither:
- At 9:49, Claude Code updated itself to 2.1.311 while the server was still running 2.1.309.
- At 9:52, a `/login` over SSH created `~/.claude/.credentials.json`, a plain-text sign-in file (see [signing in](operator-guide.md#signing-in-again)).

**Next time:** `rc-loop` now gives the server a debug log, one file per start, in `~/Library/Logs/rc-loop/` (or `RC_DEBUG_DIR`). Claude Code also writes a log per session there (`remote-control-<time>-cse_<id>.log`), a `latest` link to it, and a transcript per session (`bridge-transcript-cse_<id>.jsonl`). The transcripts hold the session's messages (user and assistant records), along with control messages that include account details and diffs of the repo's working tree (observed 2026-11-28; the one transcript we looked at on 2026-10-27 seemed to hold only control messages). They can grow large: 108 MB for one session that ran for three weeks. The debug logs hold conversation text too: messages, tool calls and tool output, which can include file contents and command output (observed 2026-10-27). Treat the folder as private. Claude Code rotates a log at 10 MB to `<name>.log.1`. A restart starts a new file, but `rc-loop` deletes logs (rotated ones too) not written to for 30 days (`RC_LOG_DAYS`), so copy the files from the bad run somewhere else. It keeps the transcripts; delete those by hand once you no longer need a session. Claude Code's own conversation history, which `claude --resume` uses, is separate, in `~/.claude/projects/`, and `rc-loop` doesn't touch it. Note the time it stopped working and the Claude Code version (`claude --version`, and the version `rc-loop` printed at its start).

## The desktop app's drop-down opens the server's own session

**Observed (2026-10-27):** choosing the Mac from the Claude desktop app's drop-down opens the server's pre-made session (the one named by `--name`, such as "My project on Studio") instead of starting a new one.

**Documented:** the server creates that session at startup "so you have somewhere to type immediately" (`claude remote-control --help`).

**Workaround:** start new sessions from the phone, or from the environment's URL at claude.ai/code (`https://claude.ai/code?environment=env_…`, shown in the server's window). `claude remote-control --no-create-session-in-dir` would stop the server pre-making that session; we haven't tried it.

## Coming back after a reboot or power loss

**Status:** works remotely with the launch agents installed (tested 2026-10-26). Someone still has to type the password twice, and sessions started from the phone don't come back.

`rc-loop` handles the server exiting. A restart of the Mac takes tmux and everything in it away. With the two launch agents in `launchd/`, they come back at login. The [operator guide](operator-guide.md#after-a-reboot-or-power-loss) has the steps.

**Observed (2026-10-26), a planned restart with FileVault on and the `rc-loop` and tunnel launch agents installed:**
- **FileVault can be unlocked over SSH.** Before macOS starts, `ssh` to the Mac shows `This system is locked. To unlock it, use a local account name and password.` Your SSH key is refused at that stage (the key list is on the encrypted disk); your account password works.
- **That unlock only boots to the login window.** Nobody is logged in (`who` is empty), so no launch agents run: no Ollama, no tunnel, no server. SSH works normally from then on.
- **Logging in through Screen Sharing** (`vnc://<mac>.local`) **starts everything.** Ollama and the tunnel started at login. The `rc-loop` agent started the `rc` tmux session about 40 seconds after login (it waits 20 seconds first), and the server came up **Connected** and signed in. A server started by launchd inside the desktop login can use the keychain, unlike one started from an SSH shell.
- **The server's own session came back** (same session ID). A session started from the phone didn't, as after a server restart (see [which sessions come back](#which-sessions-come-back-after-a-restart)); `--session-id` from its worktree brought it back.
- **Brave reopened at login** and showed a prompt asking to name the Claude Code session, which needed an **OK** click in Screen Sharing.

**Observed (2026-10-26), after a power loss on a Mac with FileVault on:**
- **The Mac stayed off until someone pressed the power button.** "Start up automatically after a power failure" was off (`pmset -g` showed `autorestart 0`).
- **It left no clean shutdown record.** `last` showed the old login ending in `crash`, and there was no shutdown cause or panic report. That's what a power cut looks like, as opposed to a deliberate shutdown.
- **Nothing ran until someone entered the password at the Mac's FileVault screen.** SSH worked a few minutes after that. (The later test showed the unlock can also be done over SSH, above.)
- **After the login at the screen:**
  - Ollama came back by itself, from its own launch agent.
  - A tunnel that had been started by hand stayed down, and the hosted app's model calls failed until someone noticed.
  - The server didn't come back. (Neither launch agent was installed yet.)

What's left:

- **Turn on `autorestart`** (System Settings → Energy → "Start up automatically after a power failure", or `sudo pmset -a autorestart 1`; check with `pmset -g | grep autorestart`). Without it, the Mac stays off after a power cut until someone presses the button. With it, the Mac comes back to the FileVault prompt, ready for the SSH unlock. Not yet seen after a real power cut.
- **Away from home**, the SSH unlock and Screen Sharing both need a way onto your home network. [Remote access](remote-access.md) has the Tailscale setup we use (2026-12-02): Tailscale on the Mac as a system daemon, which runs before login, and a subnet router on another machine at home for the FileVault prompt, when nothing on the Mac runs yet. A real reboot unlocked this way from another network worked on 2026-12-02.
- macOS can log in automatically after a power failure only if FileVault is off.

## Credentials stored in the keychain don't work over SSH

**Observed (2026-10-19):** over SSH, `gh auth status` on the Mac reported "The token in default is invalid" and `gh repo view` of a private repo failed with HTTP 401. Meanwhile, sessions on the same Mac pushed to GitHub without trouble. `gh` keeps its token in the macOS keychain, so the most likely cause is that an SSH login can't unlock the keychain. So do sign-ins, and anything that needs them (cloning a private repo, `gh` calls), from Terminal on the Mac's screen or from a session.

**Observed for Claude Code too (2026-10-19):** over SSH, `claude -p` printed `Not logged in · Please run /login`, while sessions on the same Mac were signed in and working. So start or restart the server from Terminal on the Mac's screen, or inside the existing `rc` tmux pane, never from a fresh SSH shell. Restarting inside that pane from SSH works, because the pane's shell was started inside the desktop login: the server came back signed in after `tmux send-keys` from an SSH shell (observed 2026-11-28: `rc-doctor`'s sign-in check passed for that start; the [operator guide](operator-guide.md) has the commands).

**Workaround from SSH (observed 2026-10-26):** this works while someone is logged in at the Mac's screen (`who` lists a `console` login). Have Terminal on the Mac run the start commands: write them to a `.command` file and run `open -a Terminal <file>`. Terminal runs inside the screen login, where the keychain is unlocked. The server it started came up signed in and **Connected**. The [operator guide](operator-guide.md#after-a-reboot-or-power-loss) has the exact file. A server started by the `rc-loop` launch agent at login is signed in too (observed 2026-10-26), and so is anything started in a new window of its tmux session, even from SSH (the `--session-id` command [below](#which-sessions-come-back-after-a-restart) worked that way). Two other ways didn't work:
- `launchctl asuser <uid> …` from SSH failed with `Could not switch to audit session … Operation not permitted`.
- `claude auth status` in a plain SSH shell reported `"loggedIn": false`.

**Don't `/login` over SSH (observed 2026-10-27).** It saved the sign-in to `~/.claude/.credentials.json`, a plain-text file. It also happened just before the [half-broken server](#the-server-showed-connected-but-stopped-starting-new-sessions). See [signing in again](operator-guide.md#signing-in-again) for what to do instead.

## The sign-in can lapse, and nothing says so

**Status:** happened twice; probably the sign-in expiring after about four weeks. `rc-loop` and `rc-doctor` catch it (since 2026-11-28), and signing in again fixes it without a restart (observed 2026-12-26).

**Observed (2026-11-15 to 28)**, from the server's debug logs (times UTC):
- **The sign-in went missing on Nov 15.** The server had run since Oct 26. The keychain entry `Claude Code-credentials` changed at 17:02. From 19:04, each session's token renewal failed with `No OAuth token available for refresh` (three tries, then `Refresh chain exhausted`), and the sessions' heartbeats got `401 … Token expired`. The sessions stopped answering then.
- **Nov 17 to 18: the server's own session came back briefly.** It started again at 15:56 on Nov 17 (`No access token for session fetch`), couldn't renew either, and exited on Nov 18 at 04:57 (`session_token expired … no refresh was delivered`).
- **The server kept running for eight more days with no sessions.** It went on polling for work with its environment secret, so it presumably still showed **Connected**. On Nov 25 a planned renewal of that secret got a 401.
- **Nov 26, 15:09: the server exited.** The poll got a 401 (`OAuth access token has expired`), re-registering was refused, and it logged `Fatal bridge error`.
- **From then on, every start failed, 30 seconds apart.** Each start printed `Error: You must be logged in to use Remote Control.` and exited; `rc-loop` restarted it. That made about 5,600 restarts, each with its own debug log, by Nov 28.
- **Claude Code was signed out even on the Mac's screen.** After a reboot, `claude auth status` inside the desktop login, with the keychain unlocked, reported `"loggedIn": false`. The keychain entry `Claude Code-credentials` was still there (last changed Nov 15), but Claude Code no longer treated it as a sign-in.
- **`rc-doctor` didn't check the sign-in.** From Nov 15 to 26, while the server ran without it, every check would have passed.
- **`claude auth login` in Terminal on the Mac's screen fixed it.** `rc-loop` started the server on its next try, **Connected**, under a new environment ID. No session came back: the last one had stopped ten days earlier, well past the four-hour window.

**What changed:**
- **`rc-loop` checks the sign-in before each start.** When signed out, it prints `claude isn't signed in…` in the `rc` window and checks again every minute (`RC_SIGNIN_RETRY`), without starting the server or writing a debug log.
- **`rc-doctor` reads the result** from `~/.local/state/rc-loop/status` (`RC_STATE_FILE`). It can't ask Claude Code itself, because over SSH it always looks signed out (see [the keychain item](#credentials-stored-in-the-keychain-dont-work-over-ssh)).
- **`rc-doctor` also fails if the server started more than three times in the last hour,** whatever the reason.
- **`rc-doctor` also looks in the current server's debug log** for `No OAuth token available for refresh`, `Fatal bridge error` or, since 2026-12-26, the server's `connecting -> parked after auth`, which comes first. That catches a sign-in that vanishes while the server runs, which `rc-loop`'s check can't see, since it only runs before a start. Those messages are Claude Code's own wording and may change.

**Observed again (2026-12-26)**, times UTC:
- **12:51: a session's token renewal was refused** (`OAuth refresh failed (expected): Request failed with status code 400`). In the same second Claude Code changed the keychain entry, and a later `claude auth status` in a new window of the `rc` session (about 15:35) said `"loggedIn": false`. The server had last been signed in on Nov 28, 28 days earlier.
- **13:01: the server's own connection stopped** (`[bridge:watch] connecting -> parked after auth`). It retried every 10 to 20 minutes. `No OAuth token available for refresh` only appeared at 14:36. One session failed with a 401 at 14:41; the other five kept running.
- **15:50: `claude auth login`** in Terminal on the Mac's screen.
- **16:03: the server reconnected by itself** at its next retry (`connecting -> connected`), with the five sessions still running. No restart was needed.

**So `rc-doctor` ignores a lost sign-in once the server has reconnected after it**, and says when both happened. Before that change, the old error kept the check failing until the next restart started a new log.

**Check when a sign-in ends:** run `claude auth status --text` (2.1.318 or later) in a window of the `rc` session, not over SSH. It gives a range, and Anthropic's docs say to sign in again before the earlier date; `loginExpiresAt` in the plain `claude auth status` output is the later one. Using Claude Code [doesn't extend the login](https://code.claude.com/docs/en/authentication). The docs don't say how long a sign-in lasts; for the one from 2026-12-26, the later date is 27 days on.

**Unverified:** that both lapses were expiry. We didn't record the end date of either sign-in beforehand.

## The Mac ran far below its normal speed until it was shut down

**Status:** cause unknown. It was fine after being shut down, unplugged and dusted (2026-12-27), and `rc-doctor` now watches for the heat warnings that came with it.

**Observed (2026-12-26 to 27, Mac Studio M4 Max, macOS 26.5.1, up 17 days):**
- **A job using all the performance cores ran at full speed for about 12 seconds, then at about a third.** macOS reported heat state 1 ("fair"), and there seemed to be no air from the fans. After about 8 minutes without load it was back to full speed, until the next long load.
- **The power log filled with heat warnings,** about one a second from 22:52, when the job started, to 23:35: `ThermalEvent … Ignored DarkWake thermal emergency signal`. The job stayed slow for hours after they stopped. The log also had runs of them on Dec 20 and Dec 23; we don't know whether the Mac was slow then.
- **DarkWake is the state where a sleeping Mac wakes partway to do background work.** This Mac doesn't sleep, and its log showed no sleep or wake around the warnings.
- **`pmset -g therm` showed nothing**, and Low Power Mode was off.
- **After that it was fine.** We shut it down, unplugged it, vacuumed its vents from the outside (there was little dust), and started it again about 25 minutes later. Apple Diagnostics found no fault. A 10-minute load on 10 cores stayed at 98% or more of full speed at heat state 0, in the cabinet where it had been slow, with the doors closed. The fans rose from 1,000 to about 1,160 RPM, and there were no new warnings.

**`rc-doctor` fails when there were 60 or more of these warnings** in the last 24 hours, or since the last start if that's more recent. The failure clears a day after the last warnings, whether or not the Mac is still slow. It can't see a slowdown that comes without warnings.

**If it happens again, look before shutting it down,** because that may remove the evidence:
- **Warnings:** `pmset -g log | grep ThermalEvent | tail`
- **Heat state** (0 normal, 1 fair, 2 serious, 3 critical): `osascript -l JavaScript -e 'ObjC.import("Foundation"); $.NSProcessInfo.processInfo.thermalState'`
- **Fan speeds under load,** with a fan-monitoring app. Fans still near their minimum while the Mac is slow and warm point to the fan control. Fans that speed up point to heat the Mac can't get rid of.

Then shut it down, wait a few minutes and start it again; we don't know whether a plain restart is enough. If it's still slow, run [Apple Diagnostics](https://support.apple.com/102550).

**Unverified:** that the heat control was stuck. It fits the apparent lack of airflow, but we didn't read the fan speeds while the Mac was slow. The restart, the time without power, the cooling down and the cleaning came together, so any of them may have fixed it.

## Server mode exits after about 10 minutes offline

**Status:** documented by Anthropic, not yet observed here.

If the Mac is awake but can't reach the network, `claude remote-control` gives up after roughly 10 minutes and exits. (An interactive `claude` session keeps retrying instead.) That's the reason `rc-loop` exists. A weekend of uptime with no outage doesn't exercise it. To test it: note the session IDs (see the [operator guide](operator-guide.md#before-a-planned-restart)), unplug the Mac's network for 15 minutes, plug it back in, and confirm the loop restarted the server. Then check whether the existing sessions answer from the phone or whether you only get new ones.

## Which sessions come back after a restart

**Observed (2026-10-19, Claude Code 2.1.301 to 2.1.302):** we stopped the server with `Ctrl+C` and started `rc-loop` in the same folder about a minute later.

- The session the server created when it started (the one named by `--name`) came back as the same conversation, history intact.
- A session that had been started from the phone did **not** come back. It showed as offline, and the server's capacity line read `1/32`.

Anthropic's docs say a restart in the same folder within about four hours brings back every session the server was serving, so this differs from the docs. We don't know why.

Possible causes, all unverified:
- Restore records may be kept per folder, and phone-started sessions live in worktree folders. Anthropic's docs on `--continue` describe looking in "this directory" first and then in other worktrees. That would also explain why `--session-id` worked only from the worktree folder (below). But at the next restart the main server took that same session over from the repo folder, which this explanation doesn't account for.
- Claude Code updated from 2.1.301 to 2.1.302 at the same restart.

If it reproduces, it's worth reporting upstream at [anthropics/claude-code](https://github.com/anthropics/claude-code/issues).

**After the server exits because the network was down:** untested. The docs only say to run it again "to start a new session". Check it as part of the unplug test above.

**Bringing a session back (observed working):** run `--session-id` from **the session's own worktree folder**, in its own tmux window (`Ctrl+B`, then `C`):

```sh
cd ~/code/my-project/.claude/worktrees/bridge-cse_<…> && claude remote-control --session-id session_<…>
```

The session ID is the part of its claude.ai/code URL between `/code/` and any `?`. Its worktree folder name carries the same ID after `bridge-cse_` (for example, `session_01Abc…` runs in `bridge-cse_01Abc…`); `git worktree list` shows them all. The process shows `Single session · exits when complete`: it serves only that session, exits when the session ends, and isn't restarted by `rc-loop`. The docs give a window of about four hours after the server stopped.

**If its worktree folder is gone (observed 2026-10-27):** stopping the server deleted a phone-started session's worktree folder and its branch. The worktree had no uncommitted changes. We recreated the worktree and branch at the session's last commit and ran `--session-id` from it, and the session came back up **Connected** in that folder:

```sh
cd ~/code/my-project
git worktree add -b worktree-bridge-cse_<…> .claude/worktrees/bridge-cse_<…> <commit>
```

So record each session's commit before a planned restart (see the [operator guide](operator-guide.md#before-a-planned-restart)). We don't know whether a worktree with uncommitted changes is kept.

**What happened to it at the next restart (observed 2026-10-19):** about a minute after we restarted the main server, the main server started serving that session itself, from its worktree folder. The single-session process exited at the same time. So the session ended up under `rc-loop` after all. We don't know what triggered the takeover; it may have been the first message to that session.

## Session names on the Mac reset at a restart

**Observed (2026-10-19):** sessions on the Mac address each other by a local name, and those names didn't survive a server restart:
- the server's own session showed as `my-project-1a` right after the restart, then went back to its `--name` title;
- a session that had been renamed with `/rename` came back under a generated name, `bridge-cse-<id>-<suffix>`.

The short reference in brackets (such as `[abc123]`) changed at every restart. From another machine, the same sessions kept showing their titles ("My project on Studio", the renamed title).

So after a restart, have each session list its peers again before messaging by name. This is probably related to the rename issue at the top of this page.

## Archiving a session

**Observed (2026-12-31, Claude Code 2.1.358, archiving from the iPhone app):** archiving tells the server to stop the session's process, and the server then decides about its worktree. Its debug log (`RC_DEBUG_DIR`) shows which way it went:
- **Removed**, with its branch, when the worktree had no uncommitted changes and the session had no commits of its own: `Removed agent worktree at: …`. Our session that only used the server's own `worktree-bridge-cse_…` branch went this way.
- **Kept** otherwise: `[bridge:worktree] kept <folder> dirty=false commitsAhead=46 …`. This session had worked on its own feature branch, and the server counted that branch's commits as its own although the branch had already merged. The server released the worktree's lock and didn't come back for it later.
- **Kept and still locked** when the session's process had already ended with an error: the log shows `exited status=failed` and a forced stop, no keep-or-remove line, and the server kept holding the lock until a restart.

A server restart keeps every worktree, whatever its state (`kept … commitsAhead=0`, observed 2026-12-28 and 2026-12-29), so the sessions can be brought back. On 2026-10-27, on an older Claude Code, stopping the server deleted a clean worktree instead (see [which sessions come back](#which-sessions-come-back-after-a-restart)).

So expect leftovers from any session that committed on a branch of its own, and clear them with `rc-worktrees --prune` (see [stand down a session](operator-guide.md#stand-down-a-session)).

**Earlier (2026-10-27):** archiving from the Claude desktop app ended a session the way a crash does and kept its worktree. We then used `/exit` before archiving; with the behavior above that's no longer needed.

## Only one server per folder

**Observed (2026-10-19):** running `claude remote-control --session-id …` in the repo folder while `rc-loop`'s server was running there failed with:

```
Error: Environment env_… is already being served by another `claude remote-control` instance (pid …) in /Users/…/my-project. Use that terminal, or stop it first.
```

Running it from a session's worktree folder works (see above).

## Never branch in the live clone

**Observed (2026-12-15):** a session ran `git switch -c` in the repo folder the server and its tools run from (`~/code/claude-remote-studio`) and left it on that branch, so the tools linked into `~/.local/bin` (`rc-loop`, `ask-local` and the rest) and the `claude-md/` files the global CLAUDE.md imports came from an unmerged branch for days, and infra-status flagged the Studio. Keep that folder on `main`. A session that changes this repo makes a worktree (`git worktree add -b <branch> <path> origin/main`), pushes from there, and removes the worktree when its PR merges. Check with `git -C ~/code/claude-remote-studio branch --show-current`.

## Claude in Chrome: the browser list covers your whole account

**Observed (2026-10-19):** after running `claude --chrome` on the Mac, `/chrome` listed three browsers, though the Mac had one Brave window open. The other two had connected hours earlier, matching when the browser on another of our Macs connected, so the list appears to include every browser where the extension is signed in to your account, on any machine. That's our reading of what we saw; Anthropic's docs only say you choose when more than one browser is connected. The names are generic ("Browser 1") and all three said macOS. The way to tell them apart is the connection time: the Mac's browser connected when you ran `claude --chrome` there.

Pick the Mac's browser in `/chrome` under **Select browser…**. Otherwise a session on the Mac can drive a browser on another machine, with everything you're signed into there. Then ask the session to open a tab and check it appears on the right machine.

**Unverified:** whether that choice carries over to new sessions started from the phone. The docs say Claude prompts you to pick a browser when none is chosen, so expect to pick once per session.

Also observed:
- That first `claude --chrome` wrote the extension's connection file for both Brave and Chrome, even though only Brave was installed.
- It also opened browser windows during setup, including one in another Brave profile with an unrelated old tab.
- The browser has to be running. Claude Code doesn't start it.

Documented: sessions started by `claude remote-control` begin with Chrome off unless the server runs with `--chrome`, even if Chrome is enabled by default. Set `RC_CHROME=1` in `~/.config/rc-loop.env` for that.

## `claude remote-control --help` doesn't exit

**Observed (2026-10-16, Claude Code 2.1.301):** `claude remote-control --help` printed its help and then kept running until killed. Run it in a terminal you can `Ctrl+C`, not inside a script.

## First-run questions can block a restart

`claude remote-control` asks two questions on first run: whether to enable Remote Control, and which spawn mode to use. If either is asked again after the loop restarts it, the server sits waiting for a key press in the tmux window, which you can't see from your phone. `rc-loop` passes `--spawn`, which removes the spawn-mode question. The enable question is supposed to be one-time, but that's untested across restarts.

## Some small models print their reasoning anyway

**Observed (2026-10-19):** with `qwen3:4b`, `ask-local` output includes the model's reasoning and a `</think>` tag before the answer, despite `--think=false`. With `qwen3.6:35b-a3b` (the default) the output is just the answer. If you switch models, check the output is clean before scripts depend on it, or take the text after the last `</think>`.
