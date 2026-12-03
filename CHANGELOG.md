# Changelog

All notable changes to this kit. The version in `VERSION` is the one installed on an agent.
`dam kit changes <agent>` shows what an update brings; `dam kit update <agent>` takes it.

## 0.5.1 (2026-12-03)

- Onboarding talks to you directly instead of about "the owner", and stays in the web chat: it no longer posts its questions to the Slack channel, where answers did not come back to the session.
- **On update:** nothing to do by hand.

## 0.5.0 (2026-12-03)

- No more tool exceptions on the Slack connection. The three tools the platform lists as writes but that only read (`slack_list_user_channels`, `slack_read_list`, `slack_read_list_comments`) stay blocked with the other writes. Slack Lists were never used, and channels the search does not find are now looked up through a message link the owner pastes.
- The owner usually sets nothing: a new Slack grant starts read-only. Onboarding checks the block with one call to `slack_list_user_channels`, which the gateway refuses when writes are blocked, and shows the web app steps only when a connection still allows writes.
- **On update:** for every Slack server, run the write block check from ONBOARDING.md ("Write block"). If the call goes through, the agent still has the old exceptions or allows writes: walk the owner through the web app steps there (write group **Block**, no exceptions, **Save**), then check again.

## 0.4.7 (2026-12-03)

- Onboarding checks the write block itself: after the owner confirms, it calls `slack_list_user_channels` once per Slack server. A refusal means the write group is blocked but the three read exceptions are missing (the group has to be expanded in Tool access).
- The workspace check reads only the permalink domain of one of the owner's own messages instead of searching for "a".
- **On update:** nothing to do by hand.

## 0.4.6 (2026-12-03)

- Onboarding names the connected Slack account (name, email, workspace) as a statement instead of asking "Is this your Slack account?" without saying which account.
- **On update:** nothing to do by hand.

## 0.4.5 (2026-12-03)

- Onboarding forms: the agent checks a form with `check_chat_form` before it writes the reply and sends the explanation once. Before, it sent an unchecked form with a JSON error, the platform sent it back, and the owner saw the welcome text three times. Forms stay small (at most three questions, one button).
- **On update:** nothing to do by hand.

## 0.4.4 (2026-12-03)

- The kit asks for one Slack connection. A second, optional slot showed the same connection twice in the starter kit dialog and left no way to add another one there. More workspaces are added after creation (ONBOARDING.md → Add a workspace).
- The connection note in the dialog speaks to the web app (Connect, Slack's login dialog) instead of the CLI and this repository's files.
- **On update:** nothing to do by hand.

## 0.4.3 (2026-12-03)

- Onboarding walks the owner through the write block in the web app (Settings → Connections → Tool access); the command line is only offered on request.
- Questions use the platform's chat forms (`platform-chat-forms` skill, checked with `check_chat_form`) instead of a format written from memory, which the web chat showed as raw JSON.
- **On update:** nothing to do by hand.

## 0.4.2 (2026-12-03)

- Fix: onboarding without a Slack connection waited for a write block confirmation that has nothing to confirm. The write block step is now skipped when the owner goes without Slack.
- **On update:** nothing to do by hand.

## 0.4.1 (2026-12-03)

- Fix: commands for the owner could name the kit id as the agent (e.g. `--agent ai-briefing`), which may be another agent of the owner's. Onboarding and kit updates now take the agent's name from `$PLATFORM_AGENT_NAME`.
- **On update:** nothing to do by hand.

## 0.4.0 (2026-12-03)

- The Slack write block is now the platform's: since DAM 0.3.3 the owner sets per agent and connection which Slack tools are allowed, and the credential gateway refuses every write call, on every harness and for tools Slack adds later. Onboarding gives the command.
- `scripts/install.py`, `scripts/slack-guard.sh` and `scripts/slack-tools.txt` are gone, and with them the Slack entries in `permissions.allow` and `permissions.deny`. A test without them showed no refused Slack reads in auto mode.
- A new Slack server is noticed by its tools, no longer by a SessionStart hook.
- **On update** (in this order; the old block stays until the new one is confirmed):
  1. **Platform block first.** List this agent's Slack servers and walk the owner, for each one, through the web app steps in ONBOARDING.md → Write block (Settings → Connections → the connection → **Tool access** next to this agent). A grant made before DAM 0.3.3 still allows every tool, so until this is set, only the old block below protects Slack. Wait until the owner confirms it is set for every Slack server.
  2. **No confirmation, no removal.** If the owner does not confirm (declines, skips, does not answer), stop here: keep the old block (hook, deny list, scripts) as it is and report that the update is only half done and why. If `~/scripts/slack-guard.sh` is already gone, the hook no longer blocks anything and only the deny list in `settings.json` still holds the known write tools: say so plainly. Next time the owner asks, start again at step 1.
  3. **Then remove the old block.** In `~/.claude/settings.json`, remove the `PreToolUse` entry that runs `slack-guard.sh`, the `SessionStart` entry that runs `install.py`, and every entry in `permissions.allow` and `permissions.deny` that starts with `mcp__` and names a Slack server. Keep everything else. Delete `~/.claude/.ai-briefing-owned-deny.json`, and `~/scripts/install.py`, `~/scripts/slack-guard.sh` and `~/scripts/slack-tools.txt` if still there. It takes effect from the next session.

## 0.3.5 (2026-11-26)

- Faster briefings: Slack candidates for `slack_state.py filter` now hold only `channel`, `ts` and `replies`. Copying every message text into the candidate list took about half a minute per run; the agent already has the text from reading the channel.
- **On update:** nothing to do by hand.

## 0.3.4 (2026-11-26)

- Fix: Slack threads could come back in later briefings when a run skipped the filter step or stored channel names instead of IDs. `slack_state.py` now enforces both:
  - `filter` accepts only channel IDs and rejects the whole input otherwise.
  - `filter` keeps its result as the pending set, and `mark` takes no input: it records exactly that set and fails when `filter` did not run.
- **On update:** nothing to do by hand. State keyed by channel name is converted to IDs on the next run, using `~/work/slack-channels.md`. Run `mark` without input from now on.

## 0.3.3 (2026-11-25)

- Fix: Claude Code's auto-mode classifier sometimes refused harmless Slack reads (seen with `slack_list_channel_members`). `install.py` now also puts every Slack **read** tool into `permissions.allow` for every connected workspace. Write tools stay denied and `slack-guard.sh` still checks every call. **On update:** run `python3 ~/scripts/install.py`; it takes effect from the next session.
- The private-channel check during onboarding falls back to `describe_channel_users` when `slack_list_channel_members` fails.

## 0.3.2 (2026-11-25)

- Onboarding now checks that every Slack workspace the owner wants covered has its own connection, and guides through adding one (web app or CLI, grant, restart, then continue onboarding). A channel in an unconnected workspace was reported as not found before.
- "Add a workspace" is a step-by-step guide, including how to find a channel's workspace and what to do when Slack's login does not offer it.

## 0.3.1 (2026-11-25)

- Fix: channels named during onboarding or in chat ("add channel #x") are now looked up on every connected workspace, and in the owner's own channel list with all pages when the name search finds nothing. Private channels and channels in a second workspace (e.g. `channel_not_found` on the first one) were reported as missing before.
- `slack-channels.md` stores a `permalink_base` per channel, because on Enterprise Grid one connection spans several workspace domains. **On update:** add the column to every existing line, taken from the permalink of one message in that channel.

## 0.3.0 (2026-11-25)

- Kit updates: the agent now applies a `dam kit update` itself. It takes the new definition files as they are, leaves `~/work/` untouched, re-runs `install.py` and reports what changed.
- Added `VERSION` and this changelog.

## 0.2.0 (2026-11-25)

- Onboarding asks fixed-answer questions through the harness (`AskUserQuestion`), with a numbered-list fallback.

## 0.1.0 (2026-11-25)

- First version: morning AI briefing in Slack with a News block from feeds and a Community block from Slack channels, tuned by replies in the thread.
- Default feeds: AlphaSignal, Import AI, Phil Schmid, Hugging Face Trending Papers.
- Write block for all Slack connections, detected at runtime from `~/.mcp.json`.
