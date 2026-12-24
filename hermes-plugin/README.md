# Pinnacle Odds API for Hermes Agent, by PinnWire

Get live and prematch Pinnacle odds in Hermes: moneylines, spreads, totals, player props, dropping odds and no-vig fair prices across 13 sports, including soccer, basketball, tennis, football, baseball, hockey and esports. It works as soon as you enable it, with no account and no key.

**Fast:** PinnWire's API measured [1–19 ms latency](https://pinnwire.com/latency.html) in our September 2026 path test, taken near our Amsterdam server. Your distance from it and the AI's own thinking time add to that.

The data comes from [PinnWire's Pinnacle odds API](https://pinnwire.com) through its hosted MCP server. PinnWire is an independent service, not affiliated with Pinnacle. Odds are information for adults (18+), not betting advice.

## Install

```bash
hermes plugins install pinnwire-pinnacle-odds --enable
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

1. Ask Hermes: "Get me a free PinnWire key." It asks which email to use and submits it once you agree. Or enter your email yourself at [pinnwire.com](https://pinnwire.com/#trial). Either way, the key arrives by email.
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
| `mcp__pinnwire__request_free_key` | Emails you a free key, only after you agree. Shown until you add your own key. |

The odds tools are read-only. Prices are decimal odds. There is no odds history and no way to place a bet.

## What a user should know

- Requests go to `https://pinnwire.com/mcp` with the tool name and arguments the agent picks (sport, event id, market, limits).
- `demo-hermes` in `mcp.json` is a public, rate-limited key shared by everyone. It is not a secret.
- Your email is sent to PinnWire only if you agree to a free key. It is stored with your key, and used to send it and for messages about your PinnWire account.
- PinnWire's server sees your IP address, like any website, and counts requests per key.
- The package is one connection and one skill. It has no code, shell commands, local files, background processes, telemetry or self-updater.

## Links

- [Sports odds MCP server guide](https://pinnwire.com/sports-odds-mcp-server.html)
- [Dropping odds API](https://pinnwire.com/dropping-odds-api.html)
- [No-vig fair odds API](https://pinnwire.com/no-vig-fair-odds-api.html)
- [API reference](https://pinnwire.com/llms-full.txt)
- Support: support@pinnwire.com

## License

MIT for this package. The PinnWire service has its own terms at [pinnwire.com](https://pinnwire.com).
