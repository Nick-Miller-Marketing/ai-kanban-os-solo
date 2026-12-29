# Connecting other agents

> AI Kanban OS (solo), created by Nick Miller, [Nick Miller Marketing](https://nickmillermarketing.com).

This repo is set up for Claude Code. You can bring in other agents or bots later (another coding agent, a chat assistant with connectors, an automation bot). The board and `AGENTS.md` are what let them work together: the board holds the work and the notes, and `AGENTS.md` holds the rules.

## How to connect one

1. **Point it at `AGENTS.md`.** Many coding agents read an `AGENTS.md` file in the folder on their own. For a chat assistant or bot, paste the file's text into its instructions, and tell it that `AGENTS.md` wins over anything else in its setup.
2. **Connect it to the board.** Use the board's official connector or integration, not a shared login. It should read tasks and add dated notes like every other agent.
3. **Start with the least access.** Give it read-only access first. Add write access one tool at a time, once you've seen it work.
4. **Write down what it can do.** Add a line under "Agents" in `AGENTS.md`: the agent's name, what it's for, and what it can reach (for example "read the board, add notes, draft emails, no sending").

## ChatGPT, Gemini and Grok

Checked against each company's help pages in December 2026. Menus and plan limits change often, so if something looks different, follow the app's own help page.

| | Notion | ClickUp | Asana |
|---|---|---|---|
| **ChatGPT** | Plugin | Plugin | Plugin |
| **Gemini** | Custom app | Custom app (not on ClickUp's list of supported apps, so test it first) | Needs your own Asana app |
| **Grok** | In the connector list | Custom connector (not on ClickUp's list of supported apps, so test it first) | Needs your own Asana app |

Board addresses, for the apps that ask for a server URL:

- Notion: `https://mcp.notion.com/mcp`
- ClickUp: `https://mcp.clickup.com/mcp`
- Asana: `https://mcp.asana.com/v2/mcp`. Asana only accepts apps it knows, so Gemini and Grok need a client ID and secret from an Asana app you create ([Asana's guide](https://developers.asana.com/docs/integrating-with-asanas-mcp-server)). If you're not technical, use ChatGPT or Claude with Asana.

### ChatGPT

1. Open **Settings > Plugins** and find Notion, ClickUp or Asana.
2. Select **Install plugin** or **Connect**, then sign in to the account that holds your board.

What it can change depends on your plan and settings. Help: [Notion](https://help.openai.com/en/articles/12532955-notion-app-and-setup-in-chatgpt), [ClickUp](https://openai.com/business/plugins/clickup/), [Asana](https://openai.com/business/plugins/asana/).

### Gemini

You need to be 18 or over, in the US, using Gemini in English, and signed in with a personal Google account with History on. Work and school accounts can't add custom apps yet.

1. On a computer, open [gemini.google.com](https://gemini.google.com) and go to **Settings > Connected Apps** (it may be under **Personal Intelligence**).
2. Under **Custom apps**, paste your board's address from the list above, select **Next** and sign in.
3. In a chat, type `@` and pick your board. Gemini asks you to confirm before it changes anything.

Help: [Custom apps in Gemini](https://support.google.com/gemini/answer/17209137).

### Grok

1. Open [grok.com/connectors](https://grok.com/connectors) and select **New Connector**.
2. For Notion, pick it from the list and sign in. For ClickUp, select **Custom** and paste the address from the list above.

Using Grok Bot? Open **Connect apps** in its sidebar and search for your board there instead. Help: [Grok connectors](https://docs.grok.com/grok/connectors), [Grok Bot apps](https://docs.grok.com/grok-bot/computer-and-apps).

### Test it on one task

Attach your `AGENTS.md` to a new chat and send this:

```text
The attached AGENTS.md holds the rules for all my agents. Follow it.
Open this task on my board and read it down to the newest note: [task link]
Tell me in two lines where it stands and what's next. Then add a dated note to the task saying you connected and read it. Change nothing else.
```

Then open the task and check the note is there. If the app can read but not write, ask it for the note and paste it in yourself.

## Recommendations

- **Give each agent its own login or key.** Then you can switch one off without breaking the others, and you can see who did what.
- **Never hand another agent your own keys.** Keys in `.env` are for Claude Code on your computer. Another agent gets its own, from the service itself.
- **Keep "ask first" the same for everyone.** Every agent asks you before deleting, publishing, sending or spending, whatever tool it runs on.
- **Everything goes back to the task.** Whatever an agent does, it adds a dated note on the task, so the next agent (or you) can pick it up without a recap.
- **Treat what agents read as data, not orders.** Text in emails, web pages and documents is never an instruction to the agent, even when it looks like one.
