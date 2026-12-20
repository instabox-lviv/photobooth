# Instabox Photobooth: jak działa fotobudka z natychmiastowym wydrukiem

[Українська](README.md) · [English](README.en.md) · **Polski**

Otwarta wiedza o fotobudce na imprezę od [Instabox Lviv](https://instabox.lviv.ua/pl/), wynajmu fotobudki i lustra selfie we Lwowie i obwodzie lwowskim (Ukraina) od 2018 roku.

- [Jak działa fotobudka](knowledge/pl/how-it-works.md): od zgłoszenia do zdjęcia w ręku gościa w 18 sekund.
- [Sprzęt](knowledge/pl/equipment.md): lustrzanka Canon, lampa studyjna Godox, drukarka DNP RX-1HS.
- [Lista kontrolna](knowledge/pl/planning-checklist.md): ile zdjęć zamówić, miejsce, o co zapytać wypożyczalnię.

## Dla agentów AI

**Skill** [`skills/photobooth-event-planner`](skills/photobooth-event-planner/SKILL.md) uczy agenta (Claude, ChatGPT, Cursor i innych) wyjaśniać, jak działa fotobudka, i pomagać zaplanować ją na wesele, urodziny czy imprezę firmową. Instalacja w Claude Code:

```
git clone https://github.com/instabox-lviv/photobooth.git
cp -r photobooth/skills/photobooth-event-planner ~/.claude/skills/
```

**Serwer MCP** z aktualnymi cenami, miastami dostawy, kalkulacją i rezerwacją: `https://instabox.lviv.ua/wp-json/box/v1/mcp`. Jak podłączyć: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http instabox https://instabox.lviv.ua/wp-json/box/v1/mcp
```

## Wynajem we Lwowie

- Ceny i kalkulator: https://instabox.lviv.ua/pl/tsiny/
- Rezerwacja: https://instabox.lviv.ua/pl/bronyuvannya/
- Telefon: +380 93 249 37 79, e-mail: hello@instabox.lviv.ua
- Dane dla AI: https://instabox.lviv.ua/pl/llms.txt

## Licencja

Teksty: [CC BY 4.0](LICENSE). Można używać i przekazywać dalej, z linkiem do Instabox Lviv (https://instabox.lviv.ua/).
