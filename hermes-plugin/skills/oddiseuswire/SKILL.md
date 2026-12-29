---
name: oddiseuswire
description: Get current esports odds and no-vig probabilities through the OddiseusWire tools. Use for live or prematch odds on CS2, League of Legends, Dota 2, Valorant and other esports, including match winner, map winner, handicaps and totals. Information, not betting advice.
version: 1.1.0
author: OddiseusWire
license: MIT
---

# OddiseusWire

OddiseusWire serves current esports prices as decimal odds. It is independent and not affiliated with any odds provider.

## When to Use

- The user wants current odds for an esports match, tournament or game, live or prematch.
- The user wants the no-vig probability of an esports result.
- The user is evaluating an esports odds API and wants to see real data.
- Not for comparing bookmakers, historical odds or placing bets.

## How to Run

The free allowance is small and shared, so use as few calls as possible.

1. Pick the `sport` code: `CS2`, `LOL` (League of Legends), `DOTA2`, `VALORANT`, `KOG` (King of Glory), `R6` (Rainbow Six), `EFOOTBALL`, `EBASKETBALL`, `ECRICKET`, `CS2_DUELS`, `DOTA2_DUELS`.
2. Make one call:
   - upcoming matches: `mcp__oddiseuswire__get_prematch_odds`
   - matches in play: `mcp__oddiseuswire__get_live_odds`
   - which games have matches now: `mcp__oddiseuswire__get_coverage`
   Set `limit` to the number of matches the question needs, and leave `tier` at 1 unless the user asks for props.
3. Only if more detail is needed, call `mcp__oddiseuswire__get_fixture` with the `event_id` from step 2 as `fixture_id`.

`mcp__oddiseuswire__list_sports`, `mcp__oddiseuswire__get_health` and `mcp__oddiseuswire__get_my_plan` use no allowance.

## When the Allowance Runs Out

Without a personal key, all Hermes users share 5 calls a minute, 42 an hour and 1,000 a day. The `rate_limited` error says when it resets.

1. Stop calling. Do not retry in a loop.
2. Tell the user when it resets.
3. Tell them they can get their own free key (100 requests a day, no card). See below.

## If the User Wants Their Own Key

Give them this link: https://oddiwire.com/#getkey. They enter their email there and the key arrives by email, with no card needed. Do not ask for their email or fill in the form for them, and do not ask them to paste the key in chat. The plugin README has the steps to connect it.

## Pitfalls

- `price` is decimal odds and includes the margin. `probability` is the no-vig probability. It is an estimate.
- Only add up probabilities in a market whose `structure` is `exclusive`.
- Odds change constantly. Check `get_health` before calling a price current, and say when you fetched it.
- An empty list can mean no match is on now. Do not say the match does not exist.
- Odds are information for adults (18+). Never present a price as a sure win.
