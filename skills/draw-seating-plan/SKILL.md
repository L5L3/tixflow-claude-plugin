---
name: draw-seating-plan
description: Draws and prices a reserved seating plan for a TixFlow event - rows, tables, standing zones, stage and price zones. Use when a TixFlow organizer describes a hall, shares a photo or floor plan of one, or wants to change seats, tables or seat prices.
---

# Draw a seating plan in TixFlow

Uses the tools of the TixFlow connector. If they are not available, ask the user to connect TixFlow first.

## 1. Prepare the event

1. Read the event with `get_event`.
2. If it is sold as general admission, it has to be switched with `set_seating_mode`. That **removes its visible ticket
   types**, returns it to draft and is possible only before any order. Tell the user and wait for a yes.
3. Call `list_plan_sources`. If the hall was drawn before, offer to start from that plan with `apply_plan_source`. It replaces
   the current plan and clears all prices, so confirm it first.

## 2. Agree on the layout

From the description or photo, write down for each block the number of rows, seats per row, row names, the side where seat 1
is and any curve; for tables, the number of tables and chairs, and whether a table is sold whole or by seat; for standing
areas, the capacity. Ask about what cannot be read. Do not invent seats.

## 3. Draw

1. The stage with `add_landmark`, above the seats (a smaller `y`).
2. Rows with `add_row_block`, one block for each area with its own rows. A centre aisle means two blocks.
3. Tables with `add_table`, then `duplicate_elements` for equal ones.
4. Standing areas with `add_free_zone`.

Make one change at a time. Each answer has a new `version`, which the next change needs, and a picture. Look at the picture
and fix what is wrong before going on. If the version is refused as old, read the plan again with `get_seating_plan`.

## 4. Set prices

Ask for the prices; never guess them. Create each zone with `upsert_price_zone` and give it its places in the same call or
with `assign_price_zone`. Whole tables need a whole-table zone. A free zone carries its own price.

## 5. Check

Read `get_seating_plan` once more. Tell the user the number of places in each price zone and anything that still blocks
publishing, and ask them to compare the plan with the real hall in the TixFlow portal.

Places that are sold, held or given to guests cannot be removed or re-priced, only moved. If a change is refused for that
reason, name the places and let the user decide. To take single seats off sale, for example for a sound desk, use
`close_places` instead of deleting them.
