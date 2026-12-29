# Sports Odds API for Hermes Agent: Pinnacle, FanDuel and Esports

Ask Hermes for live and upcoming odds from three independent services, in one plugin. It works as soon as you enable it, with no account and no key.

**PinnWire's Pinnacle odds API: [1–19 ms measured latency](https://pinnwire.com/latency.html).** Measured in our September 2026 path test, near our Amsterdam server. Your distance from it and the AI's own thinking time add to that.

**Odds data only.** This is not a bookmaker: it takes no bets and holds no money. It is not affiliated with, endorsed by or sponsored by Pinnacle, FanDuel or any other bookmaker or odds provider. Odds are information for adults (18+), not betting advice.

| Server | What it covers | Run by |
| --- | --- | --- |
| `pinnwire` | Pinnacle odds for 13 sports, price drops and no-vig fair prices | [PinnWire](https://pinnwire.com) |
| `fanlinewire` | FanDuel odds, price drops and market counts. Your own free key opens the full board and player props | [FanLine Wire](https://fanlinewire.com) |
| `oddiseuswire` | Esports odds for CS2, League of Legends, Dota 2, Valorant and more, with no-vig probabilities | [OddiseusWire](https://oddiwire.com) |

All three services are run by the same team, which also maintains this plugin. Each has its own server, skill, key and allowance.

## Install

```bash
hermes plugins install pinnacle-fanduel-esports-odds --enable
```

Start a new session, then try:

- "Show me Pinnacle's odds for the next 5 soccer matches."
- "Which FanDuel prices just dropped?"
- "What esports matches are live right now, and what are the odds?"

## Free use

| | Without a key | With your own free key |
| --- | --- | --- |
| Allowance, per service | 5 calls a minute, 42 an hour, 1,000 a day, **shared by all Hermes users** | 20 calls a minute, 100 a day, just for you |
| FanDuel coverage | The 20 or so markets that changed most recently, the last 12 price drops, and market counts | All of that, plus the full board with lines and player props |
| Sign-up | None | Email only, on the service's website. No card |

If a shared allowance is used up, Hermes tells you when it resets. Hourly limits reset on the hour, daily limits at 00:00 UTC.

## Use your own key

Keys are separate, so you only need one for the service you use. Hermes never asks for your email: you sign up on the website yourself.

1. Enter your email on the service's website. The key arrives by email.
2. Run its command in a terminal. Answer `Y` to the authentication question, paste the key, then `Y` to enable the tools.
3. Start a new session. Your own connection replaces the shared one for that service, and that key is sent only to that service.

| Service | Get a key | Command |
| --- | --- | --- |
| PinnWire | [pinnwire.com](https://pinnwire.com/#trial) | `hermes mcp add pinnwire --url https://pinnwire.com/mcp --auth header` |
| FanLine Wire | [fanlinewire.com](https://fanlinewire.com/#getkey) | `hermes mcp add fanlinewire --url https://api.fanlinewire.com/mcp --auth header` |
| OddiseusWire | [oddiwire.com](https://oddiwire.com/#getkey) | `hermes mcp add oddiseuswire --url https://oddiwire.com/mcp --auth header` |

Paid plans use the same steps. To go back to the shared allowance, run `hermes mcp remove` with the server name, for example `hermes mcp remove pinnwire`.

## Tools

Every tool is read-only. There is no odds history.

### Pinnacle odds (`pinnwire`)

| Hermes tool | Use |
| --- | --- |
| `mcp__pinnwire__list_sports` | The 13 sports and their ids. Free, uses no allowance. |
| `mcp__pinnwire__get_live_odds` | Odds for games in play in one sport. |
| `mcp__pinnwire__get_prematch_odds` | Odds for upcoming games in one sport. |
| `mcp__pinnwire__get_event` | Every current market for one event. |
| `mcp__pinnwire__get_prematch_lines` | Compact full-game lines for one upcoming event. |
| `mcp__pinnwire__get_drops` | Price drops from about the last 3 hours, with the no-vig fair price. |
| `mcp__pinnwire__get_health` | Whether the feed is up and how fresh it is. |

### FanDuel odds (`fanlinewire`)

| Hermes tool | Use |
| --- | --- |
| `mcp__fanlinewire__get_live_fixtures` | In-play markets that just changed. |
| `mcp__fanlinewire__get_prematch_fixtures` | Upcoming markets that just changed. |
| `mcp__fanlinewire__get_fixture_by_name` | Look for one match among the markets that just changed. |
| `mcp__fanlinewire__get_market_summary` | How many markets are open, live and pre-match, by sport. |
| `mcp__fanlinewire__get_price_drops` | The most recent price drops, before and after. |
| `mcp__fanlinewire__get_feed_health` | Whether the feed is up and how fresh it is. Uses no allowance. |
| `mcp__fanlinewire__list_games` | Your key: every NFL, NCAAF, NBA and NCAAB game in New Jersey, Kansas or Colorado. |
| `mcp__fanlinewire__get_game_odds` | Your key: named odds and lines for a game or league, filtered by market, period or player. |
| `mcp__fanlinewire__get_full_board` | Your key: every FanDuel market in every sport, by sport, event or market. |

### Esports odds (`oddiseuswire`)

| Hermes tool | Use |
| --- | --- |
| `mcp__oddiseuswire__get_coverage` | How many matches are live and upcoming, per game. |
| `mcp__oddiseuswire__get_live_odds` | Odds for matches in play. |
| `mcp__oddiseuswire__get_prematch_odds` | Odds for upcoming matches. |
| `mcp__oddiseuswire__get_fixture` | Every open market for one match. |
| `mcp__oddiseuswire__list_sports` | The game and sport codes. Uses no allowance. |
| `mcp__oddiseuswire__get_health` | Whether the feed is up and how fresh it is. Uses no allowance. |
| `mcp__oddiseuswire__get_my_plan` | Your limits and today's use. Uses no allowance. |

## What a user should know

- **Where requests go:** each server only receives its own calls: `pinnwire.com`, `api.fanlinewire.com` or `oddiwire.com`. They get the tool name and the arguments the agent picks (sport, team, event id, market, limits).
- **Shared key:** `demo-hermes` in `mcp.json` is a public, rate-limited key shared by everyone. It is not a secret.
- **No sign-up through the agent:** no tool takes an email address or creates an account.
- **Logs:** the servers see your IP address, like any website, and count requests per key.
- **Tools come from the servers:** the tool list is served live by each hosted server, so it is not fixed by this package's pinned commit.
- **The package:** three connections and three skills. No code, shell commands, local files, background processes, telemetry or self-updater.
- **Terms:** data is for personal use and odds may not be resold. See the terms for [PinnWire](https://pinnwire.com/terms.html), [FanLine Wire](https://fanlinewire.com/terms) and [OddiseusWire](https://oddiwire.com/terms.html).

## Support

- PinnWire: support@pinnwire.com
- FanLine Wire: support@fanlinewire.com
- OddiseusWire: support@oddiwire.com

## License

MIT for this package. Each service has its own terms. Pinnacle and FanDuel are trademarks of their respective owners.
