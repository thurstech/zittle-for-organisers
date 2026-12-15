# Zittle for Organisers

Run your Zittle events and workshops from a conversation with your AI assistant. Zittle is a booking platform for workshops and events in India, with a booking website for each business.

It comes in two parts:

- **The connector**, which acts as your business on Zittle. It's all you need to get started.
- **The skill** (the `skills/zittle-organiser` folder), which teaches the assistant how Zittle works: setting up a new business, launching an event, changing the schedule and prices, a weekly check-in, and reviewing your website and events for search and bookings. The connector works without it; with it, long tasks go more smoothly and the writing on your pages is better.

The first time you use the connector, the assistant opens Zittle so you can sign in. If you don't have an account yet, you can create one there, and your free trial starts as usual.

## Set it up

In Claude Code, install the plugin, which brings both the connector and the skill:

```text
/plugin install zittle-for-organisers --marketplace thurstech/zittle-for-organisers
```

On Claude Code before 2.1.275, add the marketplace first:

```text
/plugin marketplace add thurstech/zittle-for-organisers
/plugin install zittle-for-organisers@zittle
```

Then run `/mcp`, choose `zittle-for-organisers` and log in.

The steps for Claude, ChatGPT and other assistants are in Zittle's docs, on the page _Run your events from ChatGPT and Claude_.

## What to ask

- "Set up my pottery studio on Zittle."
- "Create a weekend wheel-throwing workshop at my Madhapur studio, ₹1,800 a seat."
- "Add Saturday sessions at 11am for the next month."
- "How did bookings go this week?"
- "Review my website and events. Why aren't I getting more bookings?"

The assistant previews every change and makes it only after you agree. A few choices can't be undone, such as your website address, and it asks twice before those. Refunds, payouts, bank details and your Zittle plan stay in your Zittle dashboard.

For a review backed by numbers, connect Google Analytics and a Meta Pixel to your website under **Integrations** in your dashboard. If your assistant can also read Google Analytics or Meta's ad data, it can see how many people visit each event and how many book.

## Data

The connector sends what you ask for to your Zittle account, as the business you signed in as, and only with the access you allowed. It stores nothing itself. You can disconnect an assistant at any time from **Integrations** in your Zittle dashboard. Zittle's privacy policy, linked from its website, says how your data is used.
