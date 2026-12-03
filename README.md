# Zittle for Organisers

Run your Zittle events and workshops from a conversation with your AI assistant. Zittle is a booking platform for workshops and events in India, with a booking website for each business.

It comes in two parts:

- **The connector** (`https://zittle.in/api/business-mcp`), which acts as your business on Zittle. It's all you need to get started.
- **The skill** (`skills/zittle-organiser/` in this repository), which teaches the assistant how Zittle works: setting up a new business, launching an event, changing the schedule and prices, a weekly check-in, and reviewing your website and events for search and bookings. The connector works without it; with it, long tasks go more smoothly and the writing on your pages is better.

The first time you use the connector, the assistant opens Zittle so you can sign in. If you don't have an account yet, you can create one there, and your free trial starts as usual.

## Claude (web, desktop and phone)

**Connector:** open [Zittle for Organisers in Claude's directory](https://claude.ai/directory/zittle-for-organizers) and choose **Connect**. You can also choose **Add to Claude** under **Integrations** in your Zittle dashboard.

**Skill:** until the plugin is listed in Claude's directory, add it yourself as a ZIP of this repository, with `.claude-plugin/` at the top of the ZIP (GitHub's **Download ZIP** puts everything one folder down, so make your own):

```bash
git clone https://github.com/thurstech/zittle-for-organisers.git
cd zittle-for-organisers && zip -r ../zittle-for-organisers.zip . -x '.git/*'
```

In Claude, upload it under **Customize > Plugins > Add > Upload plugin**.

## Claude Code

Install the plugin, which brings both the connector and the skill:

```text
/plugin install zittle-for-organisers --marketplace thurstech/zittle-for-organisers
```

On Claude Code before 2.1.275, add the marketplace first:

```text
/plugin marketplace add thurstech/zittle-for-organisers
/plugin install zittle-for-organisers@zittle
```

Then run `/mcp`, choose `zittle-for-organisers` and sign in.

## ChatGPT

Until Zittle for Organisers is listed in ChatGPT's directory, add it as a custom plugin. This works in ChatGPT on the web, on [plans that allow custom MCP servers](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt):

1. Open [Plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Name it Zittle for Organisers. Under **Connection**, enter `https://zittle.in/api/business-mcp`, and choose **OAuth** for authentication.
3. Tick **I understand and want to continue**, then select **Create as a plugin**.
4. Install the plugin, and sign in to Zittle when ChatGPT asks.
5. In a new chat, type **@** and pick Zittle for Organisers.

When Zittle adds tools, open the plugin on the Plugins page and select **Refresh**.

ChatGPT gets the skill once the listing is live. Until then the connector works on its own.

## Gemini CLI

```bash
gemini mcp add --transport http zittle-for-organisers https://zittle.in/api/business-mcp
git clone https://github.com/thurstech/zittle-for-organisers.git
mkdir -p ~/.agents/skills && cp -r zittle-for-organisers/skills/zittle-organiser ~/.agents/skills/
```

Start `gemini` and run `/mcp auth zittle-for-organisers` to sign in.

The Gemini app on the web and phone can't add connectors like this one yet.

## Codex

```bash
codex mcp add zittle-for-organisers --url https://zittle.in/api/business-mcp
codex mcp login zittle-for-organisers
git clone https://github.com/thurstech/zittle-for-organisers.git
mkdir -p ~/.agents/skills && cp -r zittle-for-organisers/skills/zittle-organiser ~/.agents/skills/
```

## Other assistants

Any assistant that supports remote MCP servers with OAuth sign-in can use the connector: add `https://zittle.in/api/business-mcp` as a server (it may be called a connector, app, integration or MCP server). Assistants that read [Agent Skills](https://agentskills.io) can use the skill too: copy `skills/zittle-organiser` to the folder they read skills from, often `~/.agents/skills/`.

## What to ask

- "Set up my pottery studio on Zittle."
- "Create a weekend wheel-throwing workshop at my Madhapur studio, ₹1,800 a seat."
- "Add Saturday sessions at 11am for the next month."
- "How did bookings go this week?"
- "Review my website and events. Why aren't I getting more bookings?"

The assistant previews every change and makes it only after you agree. A few choices can't be undone, such as your website address, and it asks twice before those. Refunds, payouts, bank details and your Zittle plan stay in your Zittle dashboard.

For a review backed by numbers, connect Google Analytics and a Meta Pixel to your website under **Integrations** in your dashboard. If your assistant also has Google's Analytics MCP server or Meta's ads MCP server connected, it can read how many people visit each event and how many book.

## Data

The connector sends what you ask for to your Zittle account through `zittle.in`, as the business you signed in as, and only with the access you allowed. It stores nothing itself. You can disconnect an assistant at any time from **Integrations** in your Zittle dashboard. See the [privacy policy](https://zittle.in/privacy-policy).
