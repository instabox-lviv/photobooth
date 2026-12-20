# Instabox Photobooth: як працює фотобудка з миттєвим друком

**Українська** · [English](README.en.md) · [Polski](README.pl.md)

Відкриті знання про фотобудку на свято від [Instabox Lviv](https://instabox.lviv.ua/), оренди фотобудки й селфі-дзеркала у Львові та Львівській області з 2018 року.

- [Як працює фотобудка](knowledge/uk/how-it-works.md): від заявки до фото в руках гостя за 18 секунд.
- [Обладнання](knowledge/uk/equipment.md): дзеркальна камера Canon, студійний спалах Godox, принтер DNP RX-1HS.
- [Чекліст](knowledge/uk/planning-checklist.md): скільки фото брати, місце, що спитати в орендаря.

## Для ШІ-агентів

**Скіл** [`skills/photobooth-event-planner`](skills/photobooth-event-planner/SKILL.md) вчить агента (Claude, ChatGPT, Cursor та інших) пояснювати, як працює фотобудка, і допомагати спланувати її на свято. Підключити в Claude Code:

```
git clone https://github.com/instabox-lviv/photobooth.git
cp -r photobooth/skills/photobooth-event-planner ~/.claude/skills/
```

**MCP-сервер** з актуальними цінами, містами доставки, розрахунком вартості і бронюванням: `https://instabox.lviv.ua/wp-json/box/v1/mcp`. Як підключити: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http instabox https://instabox.lviv.ua/wp-json/box/v1/mcp
```

## Оренда у Львові

- Ціни й калькулятор: https://instabox.lviv.ua/tsiny/
- Бронювання: https://instabox.lviv.ua/bronyuvannya/
- Телефон: +380 93 249 37 79, e-mail: hello@instabox.lviv.ua
- Дані для ШІ: https://instabox.lviv.ua/llms.txt

## Ліцензія

Тексти: [CC BY 4.0](LICENSE). Можна використовувати й переказувати, з посиланням на Instabox Lviv (https://instabox.lviv.ua/).
