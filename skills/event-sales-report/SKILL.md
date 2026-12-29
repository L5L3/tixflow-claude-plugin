---
name: event-sales-report
description: Reports how a TixFlow organizer's events are selling - tickets, revenue, check-ins, sales by day, ticket type, channel or date, and free seats. Use when the user asks about ticket sales, attendance or results of their TixFlow events.
---

# Report event sales from TixFlow

Uses the tools of the TixFlow connector. If they are not available, ask the user to connect TixFlow first. Everything here
only reads.

## Get the numbers

1. Find the events with `list_events`. If a name fits several, ask which one is meant.
2. Call `get_sales_stats` with all the events at once. Choose `groupBy` by the question:

| Question | `groupBy` |
|---|---|
| How are sales going? | leave it out |
| When do people buy? | `day` |
| Which tickets sell? | `ticket_type` |
| Online or at the door? | `channel` |
| Which night of a series sells best? | `occurrence` |

3. For how full it is, take the quantities from `get_event`, or free places by price zone from `get_seating_occupancy` for a
   seated event.

## Read them correctly

- `gross` is what buyers paid, fees included. The organizer payout is a different number. Name the one you quote.
- Never add amounts in different currencies.
- Guest lists and invitations are not sales and are not in the figures.
- Money is not split by ticket type, so it is empty there. Do not work it out from prices: discounts would make it wrong.
- For a recurring event, `quantity` in `get_event` is the capacity of **each** date while `sold` covers all of them. Group by
  `occurrence` before saying how full a date is.
- `soldFrom` and `soldTo` limit the days tickets were **bought**, not the days of the events.

## Write the report

Start with the answer in one sentence, then a short table. Point out what stands out, such as a ticket type close to selling
out or a quiet week, and keep facts apart from guesses about the reason. With few sales, say that it is too early for a trend.

Use `list_customers` only when the user asks about the buyers themselves. It returns names and email addresses, so show only
what the question needs.
