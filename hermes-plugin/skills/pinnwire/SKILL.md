---
name: pinnwire
description: Get current Pinnacle odds, price drops and no-vig fair prices through the PinnWire tools. Use for live or prematch odds, moneylines, spreads, totals, dropping odds, or a sharp reference price. Information, not betting advice.
version: 1.1.0
author: PinnWire
license: MIT
---

# PinnWire

PinnWire serves current Pinnacle prices as decimal odds. It is independent and not affiliated with Pinnacle.

## When to Use

- The user wants Pinnacle's current price for a match, league or sport, live or prematch.
- The user wants recent price drops, or a no-vig fair price for an outcome that dropped.
- The user is evaluating a Pinnacle odds API and wants to see real data.
- Not for other sportsbooks, historical odds or placing bets.

## How to Run

The free allowance is small and shared, so use as few calls as possible.

1. Pick the `sport_id`: 1 Soccer, 2 Tennis, 3 Basketball, 4 Hockey, 5 Football, 6 Baseball, 7 Rugby, 8 MMA, 9 Boxing, 10 Volleyball/Handball, 11 Esports, 12 Golf, 13 Cricket.
2. Make one call:
   - upcoming games: `mcp__pinnwire__get_prematch_odds`
   - games in play: `mcp__pinnwire__get_live_odds`
   - price drops: `mcp__pinnwire__get_drops` (`mode` is `live` or `prematch`)
   Set `max_events` (or `limit` for drops) to what the question needs.
3. Only if more detail is needed, call `mcp__pinnwire__get_event` or `mcp__pinnwire__get_prematch_lines` with an `event_id` from step 2.

`mcp__pinnwire__list_sports` is free. `mcp__pinnwire__get_health` uses a call, so skip it unless the data looks stale.

## When the Allowance Runs Out

Without a personal key, all Hermes users share 5 calls a minute, 42 an hour and 1,000 a day. The `rate_limited` error says when it resets.

1. Stop calling. Do not retry in a loop.
2. Tell the user when it resets.
3. Tell them they can get their own free key (100 requests a day, no card). See below.

## If the User Wants Their Own Key

Give them this link: https://pinnwire.com/#trial. They enter their email there and the key arrives by email, with no card needed. Do not ask for their email or fill in the form for them, and do not ask them to paste the key in chat. The plugin README has the steps to connect it.

## Pitfalls

- Give the `generated_at` time with any price. Odds change constantly.
- In `get_drops`, `nvp` is the no-vig decimal price, so the fair probability is 1 / `nvp`. It is an estimate.
- An empty list can mean no game is on now. Do not say the event does not exist.
- Odds are information for adults (18+). Never present a price or a drop as a sure win.
