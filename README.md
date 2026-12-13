# Louvain for Claude


Louvain is your company's memory: your mail, documents, chats and calendar, and the facts recorded from them. It is fenced to exactly what you are permitted to see.

This plugin connects Claude to Louvain and teaches Claude to use it well:

- Claude asks Louvain before searching the web.
- Claude reports a refusal as an answer rather than rephrasing the question.
- Claude offers what Louvain *infers* as a suggestion, never as a fact.
- Claude saves to Louvain only what you ask it to keep.

Every figure, date and name in a Louvain answer has been checked against the source that states it.

## What you get

| | |
|---|---|
| **Louvain tools** | Louvain's MCP server, at `https://louvain.ai/api/mcp`. |
| **Guidance skill** | Tells Claude when to reach for Louvain and how to read its answers. |
| `/louvain:ask`, then your question | Ask a question and get a verified answer with its sources. |
| `/louvain:save`, with a title if you like | Save something Claude wrote for you to your private *Saved by agents* space. |
| `/louvain:whoami` | Check the connection: who it acts for, what it can read, whether it can save. |

The `/louvain:` commands work in Claude Code and Cowork. On claude.ai the skills load, and Claude applies them when they fit.

## Getting started

You need a Louvain account. Sign up or sign in at [louvain.ai](https://louvain.ai).

### Claude (web, desktop) and Cowork

1. Go to **Customize → Plugins → Discover**, find **Louvain** and select **Add**.
2. On the plugin's **Connectors** tab, connect Louvain.
3. A Louvain window opens. Sign in and approve.

A plugin you add on claude.ai also appears in Claude Code when you sign in there with the same account.

### Claude Code, from this repository

In Claude Code, open `/plugin`, add `louvain-ai/claude-plugin` as a marketplace, then add **louvain** from it.

Then run `/mcp` in Claude Code, choose **louvain** and pick **Authenticate**. Your browser opens Louvain's approval page.

If you already added Louvain by hand as a server, remove that entry, so that Claude sees one set of Louvain tools, not two.

### Approving the connection

Louvain's approval page states what the connection may do:

- **Read.** It reads exactly what you can read. It cannot see your colleagues' sources, change workspace options, invite anyone, or act with your role, even if you are an owner.
- **Make changes for you** is optional and **off unless you turn it on**. Without it, Claude can only read. With it, Claude can use the tools listed under [What the tools can send, share, delete or record](#what-the-tools-can-send-share-delete-or-record), as you and labelled as an agent. Claude asks you before each change it makes in Louvain.

The connection lasts 30 days, then Louvain asks you to approve again. It ends at once when you disconnect it, when you leave the workspace, or when an administrator ends it.

## What the tools can send, share, delete or record

Louvain's server at `https://louvain.ai/api/mcp` comes with this plugin. All of the tools below need **Make changes for you**. Claude uses one only when you ask for it. None of them can pay for anything.

**Send or post**

- **Email and Slack messages.** Claude can draft an email from your mailbox, a Slack direct message or a post in a Slack channel you are in. Claude cannot send it: the draft waits in Louvain, and only you can send or discard it there.
- **Comments.** Claude can post a comment in the discussion on a file in a space you edit. Everyone who reads that space sees it, marked as written by an AI agent for you.
- **Agenda suggestions.** Claude can suggest an agenda item for a meeting. The meeting's colleagues see it as your suggestion, and the organiser accepts or declines it.

**Share or change who can read something**

- **Meetings.** Claude can share one of your own recorded meetings with one colleague in your workspace, or stop sharing it. This takes effect at once.
- **Spaces.** Claude can create a space. A private one only you can read; a shared one only if you are a workspace admin.
- **Moving files.** Claude can move files and folders into another space you edit. The people who can read that space can then read them.
- **Sharing a file or space, or deleting a space.** Claude can only prepare these. You confirm or discard them in Louvain.

**Delete**

- **Files and folders.** Claude can delete empty folders, and files that only agents wrote. Both stay in *Recently deleted* for 30 days. Claude cannot delete a file a person wrote, or a space.
- **Louvain's memory of you.** At your request, Claude can erase things Louvain remembers about you. This is permanent.
- **Your agents.** Claude can archive one of your custom agents, which pauses it. It is not deleted.

**Record meetings**

- Claude can send Lou, Louvain's notetaker, to one of your own calendar meetings that has a Zoom, Google Meet or Microsoft Teams link. Claude can also bring Lou in to a call now, call it off, or set a rule so Lou joins your meetings on its own.
- Lou joins the call as a participant and records the audio. The recording belongs to you in Louvain. See [What people in a recorded call are told](#what-people-in-a-recorded-call-are-told).

**Everything else** stays in spaces you can edit and in your own Louvain:

- saving, copying, renaming and tagging files;
- saving new versions of a file, with every earlier version kept;
- changing your plate and your meetings' action items;
- making custom agents, which start paused until you switch them on in Louvain.

## What people in a recorded call are told

When Lou records a call, the other people in it are told in these ways:

- **They see Lou join.** Lou is in the participant list as *Lou · Louvain notetaker*, or the name your workspace gave it.
- **Lou posts a message in the call's chat when it arrives,** saying it is taking notes and who for. There is one exception: when the person who sent Lou has used up their Ask allowance, Lou posts nothing in the chat. People can still see Lou in the participant list.
- **The platform's own notice still shows.** Where Zoom, Meet or Teams shows its own "this meeting is being recorded" notice, that notice still appears.
- **Anyone can see Lou there for the whole call,** and the host can remove it like any other participant.

Lou records audio only, never video. It leaves when everyone else has left, or after three hours.

Before you send Lou, make sure everyone in the call knows it will be recorded. Some places require everyone's consent first. That is your responsibility and your workspace's. Louvain's [recording guide](https://louvain.ai/docs/recording-meetings) says more.

### Self-hosted Louvain

This plugin points at the hosted service, `louvain.ai`. For your own deployment, connect Claude to your server directly instead, using your server's address followed by `/api/mcp`:

- **Claude Code:** add it as an HTTP server named `louvain`.
- **Claude (web, desktop):** add it as a custom connector under **Connectors**.

## Privacy: what this plugin runs, sends and stores

This plugin is text: four skills and one server address. It runs no code on your computer, adds no packages and holds no passwords or keys.

- **Where it connects.** One place: `https://louvain.ai/api/mcp`, plus Louvain's sign-in pages on `louvain.ai`. Claude connects only when you have connected Louvain.
- **What Louvain receives.** The arguments of each tool call Claude makes, for example your question, a search phrase or a document id. Louvain does not receive your conversation with Claude, Claude's memory or your chat history.
- **What Louvain keeps.**
  - Every question and answer, in your answer history. Only you can see the words of your questions. Your workspace's administrators see counts, refusals, response times and feedback, never the words.
  - Files you asked Claude to save. They are labelled as written by an agent, and only the readers of the space they were saved in can see them.
  - A record, in the workspace's audit log, of when the connection was approved, when it was last used and when it ended.
- **How long.** Answer history and saved files are kept for as long as your workspace keeps them; your workspace's administrators and Louvain's policy decide that. Disconnecting ends access at once. Files Claude saved are kept unless you choose to remove them when you disconnect.
- **Sharing.** Louvain does not sell or share your data. The subprocessors that host and run the service are listed on Louvain's [subprocessors page](https://louvain.ai/subprocessors).
- **Sign-in.** Uses OAuth in your browser. Your Louvain password never reaches Claude or this plugin, and Claude keeps the sign-in in its own secure storage.

Read Louvain's [privacy policy](https://louvain.ai/privacy). Privacy questions: privacy@louvain.ai.

## Disconnecting

- In Louvain: **Connections → Agents → Disconnect**. It takes effect immediately.
- In Claude Code: `/mcp`, then **Clear authentication**, or remove the plugin under `/plugin`.
- In Claude: **Customize → Plugins**, then remove Louvain.

## Support

- Support: support@louvain.ai
- Security: security@louvain.ai
- Documentation: [Louvain for agents](https://louvain.ai/docs/agents)
