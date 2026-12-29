---
name: set-up-event
description: Creates and prepares an event in the user's TixFlow account - a draft with its ticket types, price waves and promo codes, up to publishing. Use when a TixFlow organizer wants to create an event from a description, link or poster, change its tickets, or put it on sale.
---

# Set up an event in TixFlow

Uses the tools of the TixFlow connector. If they are not available, ask the user to connect TixFlow first.

## 1. Collect the details

Take what the user already gave. Ask, in one message, only for what is missing:

- title, date and start time;
- the venue with its city;
- every ticket type with its price, currency and quantity.

Never guess a price or a quantity. An end time, description and category are useful but not required for a draft.

## 2. Create the draft

- Call `create_event` once, with **all** ticket types in `tickets`.
- Times are the clock at the venue. Do not convert them.
- Send an `idempotencyKey`, and reuse it if you have to retry, so that no second draft appears.
- If the tool asks which organizer, ask the user.
- For reserved seats or tables, create the event without ticket types: its prices are set on the seating plan.

Then give the link to the draft and say plainly that it is **not published**.

## 3. Price waves and promo codes

- For waves such as Early Bird and Regular, one wave's `salesEnd` is the next one's `salesStart`. After the last change,
  read `salesGaps` in the answer, and tell the user about any period with nothing on sale.
- Use `create_promocode` for one named code and `create_promocodes` for many random ones, for example single-use codes for a
  partner.
- To change something that exists, read it first with `get_event` or `list_promocodes`.

## 4. Publish

A cover photo and the agreement to the refund policy can be given only by the user, in the TixFlow portal. Say so early.

Before `publish_event`, show the title, date, venue and prices, and wait for a clear yes: the event becomes public and
people can pay. If the tool lists missing items, pass on all of them with the link. Never say an event is on sale unless the
tool confirmed it.

An event that is already published changes in public at once, and a new time or place can notify the people who hold tickets.
Confirm such a change with the user before calling `update_event`.

## What is done in the portal

Refunds, cancelling or deleting an event, guest lists, team access and Stripe have no tool here. Use `get_help` to find the
right article and link, and do not claim to have done any of them.
