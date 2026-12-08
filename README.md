# stockrules

Stocks scored by seven legendary investors published rules, with comparisons and Buffett quotes. stockrules is a local forwarding client for the hosted MCP service at invest-like.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`stock_overview`** — Use this whenever the user asks about a specific public company or stock ticker in general: 'tell me about X stock', 'how is X doing', X's share price or chart, X stock analysis, valuation (P/E, forward P/E), margins, revenue, growth, debt, dividend, how far it is from its 52-week high, or 'is X ... Required: `stock`.
- **`analyze_stock`** — Use this when the user asks whether a specific stock is a good investment or a good stock or a good long-term investment, buy / hold / sell, worth it at this price, overvalued or undervalued, its moat, risks, dividends, quality, what Warren Buffett or other great investors would think, or simply ... Required: `stock`.
- **`compare_stocks`** — Use this whenever the user names 2 to 4 stocks and asks which is better, which to buy, to compare them, or writes 'X or Y' / 'X vs Y' (e.g. Required: `stocks`.
- **`check_portfolio`** — Use this when the user shares several stocks they own or are watching (a portfolio, holdings, a watchlist, 'my stocks') and wants to know how good they are. Required: `stocks`.
- **`find_stocks`** — Use this when the user asks which stocks to buy or look at, which stocks Warren Buffett (or Munger, Graham, Lynch, Fisher, Greenblatt, Terry Smith) would buy, the best quality or value stocks, stock ideas in a sector, or how many S&P 500 stocks pass Buffett's rules.
- **`buffett_quotes`** — Use this when the user asks what Warren Buffett said, wrote or thinks about a topic, industry, company or idea (e.g. Required: `topic`.
- **`get_track_record`** — Use this when the user asks whether this approach works, how accurate invest-like is, or how stocks passing the 7 investors' rules performed.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/stockrules mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "stockrules": {
      "command": "npx",
      "args": ["-y", "@reneturcios/stockrules", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/stockrules
docker run --rm ghcr.io/cloudcorprecords/stockrules stock_overview '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
stockrules stock_overview '{"stock":"test stock"}'
stockrules analyze_stock '{"stock":"test stock"}'
stockrules --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://invest-like.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so stockrules sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `stockrules error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
