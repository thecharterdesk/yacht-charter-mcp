<p align="center"><img src="logo-512.png" width="96" alt="The Charter Desk"></p>

# The Charter Desk MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-thecharterdesk-yacht-charter-mcp-501d8c12/badge.svg)](https://www.tensorblock.co/mcp/servers/github-thecharterdesk-yacht-charter-mcp-501d8c12)

[![mcptry](https://mcptry.com/badge/com.thecharterdesk/yacht-charter)](https://mcptry.com/servers/com.thecharterdesk/yacht-charter)

Live prices, availability and deals on 11,900+ charter yachts worldwide, with written quotes: sailboats, catamarans, motor yachts, gulets and houseboats, with live prices and real availability. Ask for a boat by place, dates and group size, compare prices, and request a written quote from [The Charter Desk](https://thecharterdesk.com).

- **Endpoint:** `https://thecharterdesk.com/mcp` (Streamable HTTP, remote, nothing to install)
- **Protocol:** MCP `2026-07-28` (no handshake: start with `server/discover`, and send `MCP-Protocol-Version`, `Mcp-Method` and, on `tools/call`, `Mcp-Name` with every request); and `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05` (start with `initialize`).
- **Docs:** [thecharterdesk.com/mcp/docs](https://thecharterdesk.com/mcp/docs), generated from the server itself
- **Registry:** `com.thecharterdesk/yacht-charter` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers/com.thecharterdesk%2Fyacht-charter/versions/latest)
- **Auth:** none. The six read tools need no sign-in. `request_quote` needs the guest's own email or phone, passed by the assistant, or a session from an earlier answer; a guest can also sign in with OAuth (a code sent to their email).

## Tools

| Tool | What it does | Kind |
|---|---|---|
| `search_yachts` | Search yachts by place, dates, party, kind of boat (`kind`), how it is sold (`product`), words in the name or model, a price range or a map point, with live prices and availability | read |
| `list_places` | The regions, countries, areas, towns and bases yachts leave from, each with its id and how many yachts it has | read |
| `get_yacht` | One yacht's facts and terms, and for a stay its price, extras, total and whether it is free | read |
| `show_yachts` | Shows the person one card with exactly the yachts the assistant names, each on its own stay: photo, price, required extras, total where the source states it, and the link | read |
| `price_range` | What a stay of a given number of nights costs in a place and month | read |
| `best_deals` | Discounted departures, with the same filters as `search_yachts` | read |
| `request_quote` | Asks the desk for a formal quote on one or more yachts. The desk sends a written quote, with every cost on it, to the guest's own email or phone. Nothing is booked or paid; the guest confirms the booking with the desk. | write |

The argument names of every tool are in `tools/list` and on the [docs page](https://thecharterdesk.com/mcp/docs); a name the tool does not list is refused, with the right one named.

## Arguments and answers

As `tools/list` declares them on the live server (protocol 2026-07-28, 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05). Each answer carries exactly the fields its output schema declares. This section is written by a job from the live server; do not edit it by hand.

| Tool | Arguments | Answer fields |
|---|---|---|
| `search_yachts` | `ask`, `from`, `to`, `nights`, `party`, `product`, `text`, `kind`, `place`, `placeId`, `placeAny`, `nearLat`, `nearLon`, `nearKm`, `page`, `pageSize`, `priceMin`, `priceMax`, `discountOnly`, `roomsMin`, `equipment`, `withCrew`, `licenceFree`, `sort`, `cursor`, `limit` | `understood`, `items`, `nearest`, `instead`, `window`, `total`, `cursor`, `page`, `pageSize`, `withoutPhoto`, `matched`, `alsoNamed`, `nearby`, `read`, `order`, `sortedBy`, `freshness`, `checkedAt`, `checkedNote`, `nextStep`, `noPlace`, `readAs`, `suggestions`, `noMatch`, `products`, `kinds`, `textNote`, `browsing` |
| `list_places` | `text`, `level`, `cursor`, `limit` | `understood`, `places`, `counts`, `placesPage`, `freshness`, `browsing` |
| `get_yacht` | `id` (required), `from`, `to`, `nights`, `party`, `cursor`, `limit` | `id`, `href`, `freshness`, `checkedAt`, `checkedNote`, `yacht`, `names`, `place`, `bases`, `stayRule`, `prices`, `pricesPage`, `availability`, `holds`, `deposits`, `stay`, `nextStep`, `quote`, `browsing` |
| `show_yachts` | `items` (required), `from`, `to`, `party` | `items`, `checkedNote`, `cardView` |
| `price_range` | `ask`, `place` (required), `month`, `kind`, `nights` (required), `party` | `understood`, `place`, `matched`, `placeId`, `month`, `nights`, `currency`, `items`, `range`, `thin`, `cheapest`, `months`, `monthNote`, `read`, `browsing` |
| `best_deals` | `ask`, `from`, `to`, `nights`, `party`, `product`, `text`, `kind`, `place`, `placeId`, `placeAny`, `nearLat`, `nearLon`, `nearKm`, `page`, `pageSize`, `priceMin`, `priceMax`, `discountOnly`, `roomsMin`, `equipment`, `withCrew`, `licenceFree`, `sort`, `cursor`, `limit` | `understood`, `items`, `otherOrder`, `window`, `total`, `cursor`, `page`, `pageSize`, `withoutPhoto`, `matched`, `alsoNamed`, `nearby`, `read`, `order`, `sortedBy`, `freshness`, `checkedAt`, `checkedNote`, `nextStep`, `noPlace`, `readAs`, `suggestions`, `noMatch`, `products`, `kinds`, `textNote`, `browsing` |
| `request_quote` | `email`, `phone`, `session`, `name`, `items` (required), `from`, `to`, `party`, `notes` | `status`, `enquiryRef`, `nextStep`, `session`, `sessionExpiresAt`, `aiDiscount` |

## Try it

- "Find a catamaran in Croatia for 8 people, first week of July"
- "What are the best yacht deals in Greece next month?"
- "How much does a week on a sailboat in the British Virgin Islands cost in March?"
- "Find me a skippered gulet in Turkey for a family of 6 in August"

## Connect

**Claude (claude.ai / Desktop):** Settings → Connectors → Add custom connector → `https://thecharterdesk.com/mcp`

**Claude Code:**
```sh
claude mcp add --transport http charterdesk https://thecharterdesk.com/mcp
```

**ChatGPT:** Settings → Apps & Connectors → Create → MCP server URL `https://thecharterdesk.com/mcp`

**Cursor** (`~/.cursor/mcp.json`):
```json
{ "mcpServers": { "charterdesk": { "url": "https://thecharterdesk.com/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`):
```json
{ "servers": { "charterdesk": { "type": "http", "url": "https://thecharterdesk.com/mcp" } } }
```

**Any client that only speaks stdio:**
```sh
npx -y mcp-remote https://thecharterdesk.com/mcp
```

## Limits

Browsing without an email or phone returns up to 10 rows per answer, 30 calls per 10 minutes per address. With the guest's email, phone or session: up to 20 rows, 30 calls an hour. Up to 5 quote requests a day per person. Full limits on the [docs page](https://thecharterdesk.com/mcp/docs).

## Links

- Website: [thecharterdesk.com](https://thecharterdesk.com)
- Privacy: [thecharterdesk.com/legal/privacy](https://thecharterdesk.com/legal/privacy)
- Terms: [thecharterdesk.com/legal/terms](https://thecharterdesk.com/legal/terms)
- Support: admin@thecharterdesk.com

This repository holds the public listing for the hosted server only. The server runs at thecharterdesk.com.
