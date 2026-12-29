# TixFlow for Claude

[TixFlow](https://tixflow.org) is a ticketing platform for event organizers. This plugin connects Claude to your TixFlow
organizer account, so you can set up and follow your events in a conversation.

## What you can ask

- "How many tickets have I sold for Autumn Jazz Night, by ticket type?"
- "Create a draft event called Spring Acoustic Evening on 17 September 2027 from 19:00 to 22:00 at Lucerna Music Bar,
  Prague, with Standard tickets for 350 CZK and VIP for 700 CZK."
- "Create a promo code JAZZ20 for Autumn Jazz Night: 20% off, 50 uses at most."
- "Draw this hall as a seating plan", with a photo of its floor plan.
- "Which places are still free at Gala Dinner?"
- "Who has tickets for Autumn Jazz Night?" (only for an organizer you own)
- "Prepare an email campaign draft about my next event", if campaigns are enabled for your organizer.

## Get started

1. Install the plugin.
2. Connect **tixflow** under the plugin's connectors. In Claude Code, run `/mcp` and sign in there.
3. Sign in to TixFlow and choose what Claude may do. You can leave every permission to make changes unticked.

You need a TixFlow account that owns an organizer or has editing rights in one. [Create one](https://tixflow.org/en/signup).

## What is inside

| Part | What it does |
|---|---|
| Connector `tixflow` | Reads and changes your TixFlow data through `https://tixflow.org/mcp` |
| Skill `set-up-event` | Turns a description into a draft event with its ticket types, then helps you publish it |
| Skill `event-sales-report` | Reports how your events are selling |
| Skill `draw-seating-plan` | Draws a hall with rows, tables and standing zones, and prices it |

The plugin has no scripts or hooks and runs nothing on your computer.

## What it does not do

It does not buy or sell tickets, take payments, issue refunds, cancel or delete events, invite guests, or send email
campaigns. You do these in TixFlow, and Claude can explain where.

## Your data

- Claude works with exactly the rights you have in TixFlow and the permissions you approved.
- What you ask Claude to do is sent to TixFlow as the arguments of the connector's tools. The plugin sends nothing else and
  stores nothing itself.
- Answers can contain your event and sales data. For an organizer you own, they can also contain your customers' names and
  email addresses.
- TixFlow keeps a log of the changes made through assistants. See it, or disconnect Claude, in TixFlow under
  **Settings → API & MCP**.

[Privacy policy](https://tixflow.org/en/privacy) · [Terms](https://tixflow.org/en/terms)

## If something does not work

- **A change is refused for a missing permission:** disconnect Claude in TixFlow, connect it again and leave that permission
  ticked.
- **Everything is refused until you accept the Terms:** open the [TixFlow portal](https://tixflow.org/en/portal), accept
  them and try again.
- **Anything else:** see the [help article](https://tixflow.org/en/help/ai-assistant) or write to support@tixflow.org.

## License

The files of this plugin are under the [MIT License](LICENSE). It does not cover the TixFlow service, name or logo.
