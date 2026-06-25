# anvl-api-docs

Complete API documentation for the [ANVL](https://anvl.site) platform.

Covers all public and authenticated endpoints: DexScreener proxy, Jupiter swap routing, GMGN market intelligence, Forge P2E, SIWS auth, buy feed, holder counts, and platform stats.

## View Online

→ [anvlproject.github.io/anvl-api-docs](https://anvlproject.github.io/anvl-api-docs)

## Run Locally

```bash
git clone https://github.com/anvlproject/anvl-api-docs
cd anvl-api-docs
npx serve src -p 4002
# Open http://localhost:4002
```

## Endpoints Documented

| Category | Endpoints |
|----------|-----------|
| Auth (SIWS) | nonce, verify, me, logout |
| Platform | stats |
| DexScreener | pairs, search, boosts |
| Jupiter | quote, swap, token, debug |
| GMGN | trending, trenches, token info, holders, traders, signals, security, portfolio, kline, track |
| Forge | leaderboard, blacksmiths, me, quests, crafting, convert, market |
| Live Data | ticker, buys, holders |

## Base URL

```
https://anvl.site
```

All endpoints are HTTPS only. Rate limit: 120 req / 15 min per IP.

## License

MIT — [github.com/anvlproject](https://github.com/anvlproject)
