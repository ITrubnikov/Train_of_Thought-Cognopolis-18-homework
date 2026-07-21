# MCP-сервер лесоруба (живой Cognopolis)

`cognopolis_mcp_server.py` — MCP-сервер поверх живого API игры
[kindomklaster.com](https://kindomklaster.com). Тот же файл, что в домашке
модуля 14.5, плюс один новый инструмент — `get_goal`.

## Инструменты

| Tool | Что делает | Метод API |
| --- | --- | --- |
| `get_goal` | читает поручение жителя из ратуши (личный слот `/assignment`, иначе доска целей поселения) — нормализует в `{source, type, resource, target, flavor}` | GET `/assignment`, GET `/settlement/goals` |
| `get_character` | позиция, hp, рюкзак, склад (`stored`) | GET `/character` |
| `get_map` | тайлы поселения (`tree` → wood, `rock` → stone) и враги | GET `/map` |
| `move` | шаг в сторону; возврат на дом `(0,0)` авто-банкает рюкзак | POST `/actions/move/<dir>` |
| `gather` | добыть ресурс с текущей клетки в рюкзак | POST `/actions/gather` |

Плюс resource `cognopolis://map` — та же карта правильным примитивом (клиенты,
умеющие только tools, берут карту `get_map`-ом).

Контракт — дословно лесоруб из 11.5/14.5: конверт успеха `{result, cooldown,
character}`, обучающие ошибки `{code, message}` (`no_resource_here`,
`inventory_full`, `at_map_edge`, `character_on_cooldown`, `invalid_token`).

## Запуск руками (проверить сервер)

```bash
cd mcp-server
python -m venv .venv && source .venv/bin/activate   # python --version ≥ 3.10
pip install -r requirements.txt
cp .env-example .env                                 # впишите COGNOPOLIS_TOKEN
python cognopolis_mcp_server.py                      # stdio-сервер (Ctrl-C — выход)
```

В обычной работе сервер запускает не человек, а OpenClaw — подпроцессом по stdio,
передавая под-токен через env. См. `../config/openclaw.json5.example`.

## Токен

Под-токен жителя (экран «Жители» в игре) — только через `.env` рядом с сервером
или переменную окружения `COGNOPOLIS_TOKEN`; в сам протокол MCP токен не попадает,
модель его не видит. Другой мир — переменная `COGNOPOLIS_BASE_URL`.
