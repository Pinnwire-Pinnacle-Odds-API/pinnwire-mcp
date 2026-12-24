# PinnWire for Hermes Agent

Ask Hermes for current Pinnacle odds. Works right after you enable it: no account, no key.

PinnWire is an independent service, not affiliated with Pinnacle. Odds are information for adults (18+), not betting advice.

## Install

```bash
hermes plugins install pinnwire --enable
```

Start a new session, then try:

- "Show me Pinnacle's odds for the next 5 soccer matches."
- "Which prematch basketball prices dropped the most in the last few hours?"
- "What's the no-vig fair price on the biggest tennis drop right now?"

## Free use

| | Without a key | With your own free key |
| --- | --- | --- |
| Allowance | 5 calls a minute, 42 an hour, 1,000 a day, **shared by all Hermes users** | 20 calls a minute, 100 a day, just for you |
| Sign-up | None | Email only, no card |

If the shared allowance is used up, Hermes tells you when it resets. Hourly limits reset on the hour, daily limits at 00:00 UTC.

## Use your own key

1. Enter your email at [pinnwire.com](https://pinnwire.com/#trial). The key arrives by email.
2. Run this in a terminal. Answer `Y` to the authentication question, paste the key, then `Y` to enable the tools:

   ```bash
   hermes mcp add pinnwire --url https://pinnwire.com/mcp --auth header
   ```

3. Start a new session. Your own connection replaces the shared one.

Paid plans use the same steps. To go back to the shared allowance, run `hermes mcp remove pinnwire`.

## Tools

| Hermes tool | Use |
| --- | --- |
| `mcp__pinnwire__list_sports` | The 13 sports and their ids. Free, uses no allowance. |
| `mcp__pinnwire__get_live_odds` | Odds for games in play in one sport. |
| `mcp__pinnwire__get_prematch_odds` | Odds for upcoming games in one sport. |
| `mcp__pinnwire__get_event` | Every current market for one event. |
| `mcp__pinnwire__get_prematch_lines` | Compact full-game lines for one upcoming event. |
| `mcp__pinnwire__get_drops` | Price drops from about the last 3 hours, with the no-vig fair price. |
| `mcp__pinnwire__get_health` | Whether the feed is up and how fresh it is. |

All tools are read-only. Prices are decimal odds. There is no odds history and no way to place a bet.

## What a user should know

- Requests go to `https://pinnwire.com/mcp` with the tool name and arguments the agent picks (sport, event id, market, limits).
- `demo-hermes` in `mcp.json` is a public, rate-limited key shared by everyone. It is not a secret.
- PinnWire's server sees your IP address, like any website, and counts requests per key.
- The package is one connection and one skill. It has no code, shell commands, local files, background processes, telemetry or self-updater.

## Links

- [MCP guide](https://pinnwire.com/sports-odds-mcp-server.html)
- [API reference](https://pinnwire.com/llms-full.txt)
- Support: support@pinnwire.com

## License

MIT for this package. The PinnWire service has its own terms at [pinnwire.com](https://pinnwire.com).
