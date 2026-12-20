# Instabox Photobooth: how an instant-print photo booth works

[Українська](README.md) · **English** · [Polski](README.pl.md)

Open knowledge about photo booths for events by [Instabox Lviv](https://instabox.lviv.ua/en/), a photo booth and selfie mirror rental in Lviv and the Lviv region, Ukraine, since 2018.

- [How a photo booth works](knowledge/en/how-it-works.md): from the request to a photo in the guest's hands in 18 seconds.
- [Equipment](knowledge/en/equipment.md): Canon DSLR, Godox studio flash, DNP RX-1HS printer.
- [Checklist](knowledge/en/planning-checklist.md): how many prints to book, the spot, what to ask a rental.

## For AI agents

**Skill** [`skills/photobooth-event-planner`](skills/photobooth-event-planner/SKILL.md) teaches an agent (Claude, ChatGPT, Cursor and others) to explain how a photo booth works and to help plan one for a wedding, birthday or corporate event. Install in Claude Code:

```
git clone https://github.com/instabox-lviv/photobooth.git
cp -r photobooth/skills/photobooth-event-planner ~/.claude/skills/
```

**MCP server** with live prices, delivery towns, price calculation and booking info: `https://instabox.lviv.ua/wp-json/box/v1/mcp`. How to connect: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http instabox https://instabox.lviv.ua/wp-json/box/v1/mcp
```

## Rental in Lviv

- Prices and calculator: https://instabox.lviv.ua/en/tsiny/
- Booking: https://instabox.lviv.ua/en/bronyuvannya/
- Phone: +380 93 249 37 79, e-mail: hello@instabox.lviv.ua
- Data for AI: https://instabox.lviv.ua/en/llms.txt

## License

Texts: [CC BY 4.0](LICENSE). Free to use and retell, with a link to Instabox Lviv (https://instabox.lviv.ua/).
