# Onboarding: first run

Sets up a new ai-briefing agent, **once per agent**. Every step is safe to repeat and never overwrites an existing file under `~/work`.

Skip if `~/.ai-briefing-onboarded` exists. Then only [`AGENTS.md`](AGENTS.md) applies, unless the owner wants to **add a workspace** (below).

**Who you talk to.** In this runbook, "the owner" is the person in this conversation. Talk to them directly ("you", "your Slack account"), never about "the owner" in the third person. Run the whole onboarding in this conversation: ask here and wait for the answer here. Never post onboarding questions to the Slack channel (`post`, `start_thread`); the channel is for questions after onboarding.

Talk to the owner in the language they write in. If they have not written yet, use the language of the platform's message that started this session.

**How to ask.** When this conversation announces chat forms, ask every question with fixed answers (yes/no, a choice, a pick from a list) as a chat form: take the format from the `platform-chat-forms` skill, never write it from memory. **Check first, then reply once:** build the form, run `check_chat_form` on it until it passes, and only then write your reply, with the explanation once and the checked form at its end. Never send a form you have not checked, and never repeat the explanation in a second message. Keep forms small: at most three questions, choices and text fields only, and one button. Put your recommendation first. When the owner has to do something elsewhere (e.g. in the web app), the form only asks them to confirm it is done. Open questions (names, topics, URLs) are text fields or plain text. Without chat forms (e.g. in a Slack thread), ask in plain text with a numbered list.

**Names.** In every web app step and command you give the owner, `<agent>` is this agent's name from `$PLATFORM_AGENT_NAME` (never the kit id, which may be another agent of the owner's), and `<connection>` is the Slack server's name from `~/.mcp.json`, which is the connection's name.

**Checklist first:** call `set_onboarding_checklist` with these steps and tick each one with `complete_onboarding_step`:

1. `guard`: Write block checked
2. `owner`: Owner and language confirmed
3. `interests`: Interests defined
4. `sources`: Feeds defined
5. `channels`: Slack channels defined (optional)
6. `schedule`: Time and days defined
7. `test`: Test briefing posted

The agent's schedules stay on hold until step 9 completes onboarding.

## 1. Write block (`guard`)

List this agent's Slack servers: every MCP server whose tools start with `slack_` (e.g. `slack-account`); `~/.mcp.json` lists them, each with a URL on `mcp.slack.com`. If the list is empty, no Slack connection is granted. Without one there is only the News block. Offer **Add a workspace** (below); the owner may also skip Slack.

**Are all workspaces connected?** Each Slack connection covers exactly **one** workspace. A channel in a workspace without its own connection is invisible to this agent, and searching for it ends in "not found". So, when the list is not empty, name the connected servers and ask: *"Are all Slack workspaces you want me to cover connected?"*

- **"Yes, that's all" (Recommended):** continue.
- **"I need to add one":** walk through **Add a workspace** (below). A new connection reaches the agent only after a restart, so stop onboarding here and tell the owner: *after the restart, come back to this chat and write "continue".* Then start again at step 1; every step is safe to repeat.
- **"I'm not sure":** explain how to tell: in Slack, the workspace switcher shows every workspace they are in, and a message link of a channel shows its workspace in the domain (`https://<workspace>.slack.com/archives/…`). A channel that later cannot be found is the typical sign of a missing connection.

**Write block** (skip it, and the sentence after it, when the owner goes without Slack). The platform blocks Slack writes, not this agent: the credential gateway refuses every write call on every harness, including tools Slack adds later. A new Slack grant starts read-only, so the owner usually has nothing to set. Check it on every Slack server: call `slack_list_user_channels` with `limit: 1` and use nothing from its result. The platform lists this tool as a write tool, so a refusal ("Refused by the platform's egress gateway") proves that writes are blocked. Never call any other write tool to test the block.

- **Refused on every server:** tell the owner in one sentence that the platform blocks Slack writes for this agent, and tick `guard`.
- **It goes through on a server:** that connection lets this agent write (or still has a tool exception from an older version of this kit). Walk the owner through it in the web app, one connection at a time, with the names filled in. They need no command line:
  1. Open **Settings → Connections** and expand the connection `<connection>`. It lists the agents that use it.
  2. Next to `<agent>`, click **Tool access**.
  3. Set the group of write tools to **Block**. If tools inside that group have their own **Allow**, set them back to follow the group.
  4. Click **Save**. It takes effect at once, without a restart.

  Ask the owner to confirm, then check again. Tick `guard` only when the call is refused on every server. Give the command line only if the owner asks for it:

  ```bash
  dam connection scope <connection> --agent <agent> --write block --reset-tool slack_list_user_channels --reset-tool slack_read_list --reset-tool slack_read_list_comments
  ```

Say once, in plain words: *This agent reads Slack as you. Never share it, and bind it only to a private channel with only you in it.*

## 2. Owner and workspaces (`owner`)

- `slack_read_user_profile` **without** `user_id` on the first Slack server: that is the owner. Tell the owner, as a statement and not as a question, whom the connection acts as: the name, email and workspace from that profile, e.g. *"Slack shows this connection as Simon Gentner (simon@example.com) in the workspace IBM Data and AI."* Add that they can say so if that is not them. Never ask about the account without naming it. If the owner says it is not them, someone else's Slack account is connected: stop. Otherwise the owner is confirmed when they continue.
- For every Slack server: one search with `slack_search_public_and_private` (filter `from:<@USER_ID>` with the owner's user ID on that server, `limit: 1`), and take only the `permalink_base` from the permalink; do not read, quote or summarize the hit. Suggest a workspace name.
- `language`: the language the owner writes in during this onboarding. Mention that replies always follow the language of their message and that only the scheduled briefing uses `language`.
- Ask for the title of the Community block (suggestion: "🏢 <workspace name> Community", or just "🏢 Community", in `language`).

## 3. Create the working files

```bash
mkdir -p ~/work/briefings ~/work/state
for f in interests sources feedback slack-channels; do
  [ -f ~/work/$f.md ] || cp ~/templates/$f.md ~/work/$f.md
done
```

## 4. Interests (`interests`)

Show the topics from `~/work/interests.md` and ask: *What of this interests you, what is missing, what do you never want to see?* Turn the answer into topics with a priority (high, medium, low) and exclusions, with the owner's own words in the "examples" column.

## 5. Feeds (`sources`)

Show the feeds from `~/work/sources.md` and ask which stay and which to add (RSS, Atom or the HF Daily Papers API). For every new host, propose a rule with `egress_proposal`. Then check:

```bash
python3 ~/scripts/fetch_feeds.py --dry-run --since-hours 48 | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['per_source'], d['errors'])"
```

Show the owner every source with an error: either the network rule is missing or the feed is broken.

## 6. Slack channels (`channels`, optional)

Ask: *Which Slack channels should I watch for the Community block?* Find each name per [`AGENTS.md`](AGENTS.md) → "Finding a channel by name" (every server; for a private channel the owner may need to paste a message link), take its `permalink_base`, and add it to `~/work/slack-channels.md`. Report every name you could not find, with the servers you searched. If the owner says such a channel is in another workspace, guide them through **Add a workspace** (below) and add the channel after the restart. An empty list is fine; then the Community block is left out.

## 7. Write `~/work/CONFIG.md`

Exactly in this shape (values are examples):

```markdown
# Configuration: ai-briefing

- owner_name: Jane Doe
- owner_slack_user_id: U0123ABCD
- language: German
- community_title: 🏢 Example Corp Community
- briefing_time: 09:00
- days: MO,TU,WE,TH,FR
- timezone: Europe/Berlin
- channel_id: C0123ABCD

## workspaces

| server | workspace | permalink_base |
| --- | --- | --- |
| slack-account | Example Corp | https://example.enterprise.slack.com |
```

## 8. Schedule and channel (`schedule`)

Ask for the time, days and time zone (suggestion: weekdays 09:00, Europe/Berlin). The kit creates the schedule `morning-briefing` with this default. Check it with `mcp__platform-outbound__list_schedules`. If the wish differs, create a new one with `create_schedule` (same name and task text, `rrule: FREQ=WEEKLY;BYDAY=<days>;BYHOUR=<HH>;BYMINUTE=<MM>`, `timezone`, `sessionMode: fresh`), then delete the old one. Never use an in-process cron.

Check the bound channel with `mcp__platform-outbound__describe_channel` (`channel: "slack"`) and its members with `slack_list_channel_members` (if that fails, `mcp__platform-outbound__describe_channel_users`). No channel bound: ask the owner to create a private channel, invite the DAM bot and bind it (`/dam bind` in the channel, or agent → Channels → Add Slack channel in the web app, or `dam channel slack connect <agent> --channel-id <ID> --no-ambient`). Other members: warn and continue only when the channel is private.

## 9. Test briefing and finish (`test`)

Create a **test briefing** per [`AGENTS.md`](AGENTS.md) (`--since-hours 24`, mark nothing) and post it into the channel. Ask the owner what to change and apply it.

```bash
date -u +%Y-%m-%dT%H:%M:%SZ > ~/.ai-briefing-onboarded
```

Then call `mark_onboarding_complete` and summarize briefly:

1. the `CONFIG.md`
2. when the briefing arrives
3. feedback goes as a reply in the thread ("3 was great", "more on X", "new feed: …", "add channel #y")
4. never share this agent

## Add a workspace (any time)

Guide the owner through these steps, with this agent's name filled in for `<agent>`:

1. **Find the workspace:** in Slack, open a channel of that workspace and copy a message link; the domain is the workspace (`https://<workspace>.slack.com/…`).
2. **Create the connection:**
   - Web app: Settings → Connections → **Add connection** → Apps → **Slack Account** → **New**. In Slack's login dialog, pick that workspace in the top-right corner.
   - CLI: `dam connection connect slack --name slack-<workspace>`, and pick the workspace in the login dialog.
3. **Grant it to this agent:** in the web app under the agent's connections, or `dam connection grant <agent> --connection slack-<workspace>`. A new grant starts read-only; the write block check after the restart confirms it.
4. **Restart the agent:** in the web app, or `dam agent restart <agent>`.

If Slack's login dialog does not offer the workspace, the DAM Slack app is not installed there; only that workspace's admins can add it.

After the restart, the new server's Slack tools are there. Run the "workspaces" part of step 2 for it, run the write block check from step 1 for it, add the row to `## workspaces` and confirm it in one sentence. Ask whether to look up any channels there again that were not found before.
