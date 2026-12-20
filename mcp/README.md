# Instabox Lviv MCP server

Remote MCP server (Streamable HTTP, no auth, read-only) with live prices of Instabox Lviv photo booth and selfie mirror rental in Lviv and the Lviv region, Ukraine.

**URL:** `https://instabox.lviv.ua/wp-json/box/v1/mcp`

## Tools

| Tool | What it does |
|---|---|
| `get_prices` | Hourly rates, packages (100 / 200 prints), promotions, New Year surcharge, delivery rules. UAH. |
| `get_delivery_towns` | Towns of the Lviv region with distance from Lviv and delivery price. |
| `calculate_price` | Total price for device (`photobooth`, `mirror`, `both`), package (`hourly`, `basic`, `premium`), hours, date and town, exactly like the calculator on https://instabox.lviv.ua/tsiny/. |
| `get_booking_info` | Booking page (uk / en / pl), phone, messengers, working hours. |

Prices come from the site settings, so they are always current. The server never sends booking requests: the person books on the site or by phone.

## Connect

**Claude Code**

```
claude mcp add --transport http instabox https://instabox.lviv.ua/wp-json/box/v1/mcp
```

**Claude Desktop / claude.ai:** Settings → Connectors → Add custom connector → paste the URL.

**Cursor, VS Code and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "instabox": { "type": "http", "url": "https://instabox.lviv.ua/wp-json/box/v1/mcp" }
  }
}
```

## Example

> "How much is a photo booth for 5 hours on June 12 in Pustomyty?"

The agent calls `calculate_price` with `{"device": "photobooth", "package": "hourly", "hours": 5, "date": "2027-06-12", "town": "Pustomyty"}` and gets the total, the free extra hour, delivery and its discount.

---

**Українською:** MCP-сервер з актуальними цінами Instabox Lviv: ціни, міста доставки, розрахунок вартості, як забронювати. Підключення в Claude Code: `claude mcp add --transport http instabox https://instabox.lviv.ua/wp-json/box/v1/mcp`.

**Po polsku:** serwer MCP z aktualnymi cenami Instabox Lviv: ceny, miasta dostawy, kalkulacja, rezerwacja. Podłączenie w Claude Code: `claude mcp add --transport http instabox https://instabox.lviv.ua/wp-json/box/v1/mcp`.
