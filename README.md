# Taskumi for Claude

![Taskumi](./assets/icon.png)

[Taskumi](https://taskumi.com) is a focus planner for people and teams: three
tasks per context for today, a backlog for everything else, plus boards,
spaces, comments, reminders and whiteboards. This plugin connects Claude to your
Taskumi account so you can plan and run your work from a conversation.

## What's inside

- **Taskumi connector** — the remote MCP server at `https://api.taskumi.com/mcp`.
  It offers tools to read and search tasks, plan your day, add, move, finish and
  assign tasks, comment, set reminders, manage boards, labels and spaces, and
  pick up agent jobs your team hands to Claude. It also offers two prompts,
  *Plan my day* and *Weekly review*.
- **taskumi-planning skill** — teaches Claude how Taskumi works: the
  three-per-context limit, where new ideas go, how to work across several
  organisations, and to confirm before anything permanent.

## Setup

1. Install the plugin from the Claude directory, or add the connector by URL:
   `https://api.taskumi.com/mcp`.
2. When Claude first uses Taskumi, a browser window opens on
   `api.taskumi.com`. Sign in to Taskumi, choose the organisation, and choose
   **read only** or **read and write** access.
3. Ask Claude something like "plan my day in Taskumi" or "what's overdue in the
   Marketing space?".

You need a Taskumi account; sign up at [app.taskumi.com](https://app.taskumi.com).

In Claude Code you can also install it straight from this repository:

```
/plugin marketplace add ravi1610/taskumi-claude-plugin
/plugin install taskumi@taskumi
```

## Examples

- "Plan my day in Taskumi and suggest my three work tasks."
- "Add 'renew the domain' to my home backlog."
- "Move the onboarding checklist task to this month and assign it to Priya."
- "Summarise the comments on the pricing page task."
- "Do a weekly review of what I finished and what slipped."

## What it sends and where

- The plugin runs nothing on your computer. It points Claude at Taskumi's
  remote MCP server, `https://api.taskumi.com/mcp`, and nothing else.
- Sign-in is OAuth 2.1 with PKCE. Claude receives a short-lived access token
  limited to the organisation and access level you chose. Taskumi never sees
  your Claude conversations; it receives only the tool calls Claude makes and
  their arguments.
- Every change made through Claude is recorded in the task's history as made
  "via Claude".
- You can disconnect Claude at any time in Taskumi under **Settings →
  Integrations**, which revokes its access immediately.

## Privacy policy

This plugin collects nothing itself. Taskumi's privacy policy, covering what
data is collected, how it is used and stored, third-party sharing, retention and
how to contact us, is at [taskumi.com/privacy](https://taskumi.com/privacy). Terms of service:
[taskumi.com/terms](https://taskumi.com/terms). Privacy questions:
privacy@taskumi.com.

## Support

Full documentation: [taskumi.com/mcp](https://taskumi.com/mcp). Help and contact: [taskumi.com/contact](https://taskumi.com/contact) or hello@taskumi.com.

## License

MIT — see [LICENSE](./LICENSE).
