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
| `/louvain:ask <question>` | Ask a question and get a verified answer with its sources. |
| `/louvain:save [title]` | Save something Claude wrote for you to your private *Saved by agents* space. |
| `/louvain:whoami` | Check the connection: who it acts for, what it can read, whether it can save. |

The `/louvain:` commands work in Claude Code and Cowork. On claude.ai the skills load, and Claude applies them when they fit.

## Getting started

You need a Louvain account. Sign up or sign in at [louvain.ai](https://louvain.ai).

### Claude (web, desktop) and Cowork

1. Go to **Customize → Plugins → Discover**, find **Louvain** and select **Add**.
2. On the plugin's **Connectors** tab, connect Louvain.
3. A Louvain window opens. Sign in and approve.

A plugin you add on claude.ai also appears in Claude Code when you sign in there, as `louvain@synced`.

### Claude Code, from this repository

```bash
claude plugin marketplace add louvain-ai/claude-plugin
claude plugin install louvain@louvain
```

Then run `/mcp` in Claude Code, choose **louvain** and pick **Authenticate**. Your browser opens Louvain's approval page.

If you already added Louvain by hand, remove that entry with `claude mcp remove louvain`, so that Claude sees one set of Louvain tools, not two.

### Approving the connection

Louvain's approval page states what the connection may do:

- **Read.** It reads exactly what you can read. It cannot see your colleagues' sources, change workspace options, invite anyone, or act with your role, even if you are an owner.
- **Make changes for you** is optional and **off unless you turn it on**. With it, Claude can work as you, labelled as an AI agent, in your private *Saved by agents* space and in spaces you edit whose admin hasn't blocked agents:
  - save, copy, move and rename files and folders, and save new versions of files, with earlier versions kept;
  - post in a file's discussion and change your plate;
  - delete empty folders and files only agents wrote, which stay in Recently deleted for 30 days.

  Moving something to another space changes who can read it. Claude can't share anything, change who a space is shared with, delete a space or a file a person wrote, or delete anything for good. Claude asks you before each change it makes in Louvain.

The connection lasts 30 days, then Louvain asks you to approve again. It ends at once when you disconnect it, when you leave the workspace, or when an administrator ends it.

### Self-hosted Louvain

This plugin points at the hosted service, `louvain.ai`. For your own deployment, connect Claude to your server directly instead, using your server's address followed by `/api/mcp`:

- **Claude Code:** add it with `claude mcp add` as an HTTP server named `louvain`.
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
- In Claude Code: `/mcp`, then **Clear authentication**, or `claude plugin uninstall louvain`.
- In Claude: **Customize → Plugins**, then remove Louvain.

## Support

- Support: support@louvain.ai
- Security: security@louvain.ai
- Documentation: [Louvain for agents](https://louvain.ai/docs/agents)
