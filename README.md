# Модуль 18 — always-on лесоруб на OpenClaw (живой Cognopolis)

Домашка к Модулю 18 «OpenClaw — always-on на мессенджерах» (лекция на сайте курса).

Это **прямое продолжение** линии лесорубов курса. Один и тот же житель поселения
[Cognopolis](https://kindomklaster.com), один и тот же контракт `move` / `gather` /
`get_map` / `get_character`, но мозг всё выше по автономности:

- **11.5** — tools классами прямо в коде, чат в Gradio;
- **13.6** — те же tools плюс выученный skill;
- **14.5** — tools уехали в MCP-сервер, агент забирает их каталогом;
- **14** — агент со справочником (RAG) над теми же tools;
- **18 (здесь)** — мозг переехал из чата в **always-on демон OpenClaw**. Никто не
  сидит в чате: агент сам просыпается по heartbeat, сам читает своё **поручение из
  ратуши** и доводит дело до конца. Ровно один кейс — «собрать N дерева».

Тот же `cognopolis_mcp_server.py`, что вы подключали в 14.5, — теперь его запускает
не Gradio-приложение, а OpenClaw; добавлен единственный новый инструмент `get_goal`,
чтобы агент брал задачу из ратуши сам, а не получал её текстом.

## Что должно получиться

Вы ставите жителю в ратуше (Town Hall) поручение «собрать N дерева», включаете пульс —
и OpenClaw-агент раз за разом сам ходит к деревьям, рубит, носит на склад и
останавливается, когда `stored.wood >= N`. Артефакт — переписка/лог, где видно, как
агент прочитал поручение, набрал дерево и доложил «выполнено» с подтверждением по складу.

## Что нужно до начала

- **OpenClaw установлен и запущен** — по [домашке базового модуля 18](https://github.com/ITrubnikov/Train_of_Thought-homework/tree/main/notebooks/module-18-openclaw) (Gateway, канал, pairing). Канал (Telegram) удобен, чтобы командовать агентом и видеть отчёты, но не обязателен — можно работать через Control UI.
- **Python 3.10+** — для MCP-сервера (требование `fastmcp`; системный python3 на macOS — 3.9, запасной путь `uv venv --python 3.11`).
- **Под-токен вашего жителя Cognopolis** — экран «Жители» в игре. Токен уходит только MCP-серверу через env, модель его не видит.
- Прочитанная лекция модуля 18 и хотя бы одна из практик 11.5/14.5 (тот же контракт лесоруба).

## Шаги

### 1. Забрать этот репозиторий

```bash
git clone https://github.com/ITrubnikov/Train_of_Thought-Cognopolis-18-homework.git
cd Train_of_Thought-Cognopolis-18-homework
```

### 2. Поставить зависимости MCP-сервера

```bash
cd mcp-server
python -m venv .venv && source .venv/bin/activate   # python --version ≥ 3.10
pip install -r requirements.txt
python cognopolis_mcp_server.py    # быстрый smoke: сервер стартует по stdio; Ctrl-C — выход
cd ..
```

### 3. Подключить сервер к OpenClaw

Возьмите фрагмент из [`config/openclaw.json5.example`](config/openclaw.json5.example) и впишите в свой `~/.openclaw/openclaw.json` (либо добавьте сервер командой `openclaw mcp add cognopolis`): блок `mcp.servers.cognopolis` с **абсолютным** путём к `mcp-server/cognopolis_mcp_server.py`, интерпретатором **из `.venv`** (`mcp-server/.venv/bin/python` — голый `python` возьмёт системный, без зависимостей) и под-токеном в `env.COGNOPOLIS_TOKEN`. OpenClaw поднимет сервер stdio-подпроцессом и заберёт его инструменты. Проверка:

```bash
openclaw mcp list                 # сервер cognopolis виден
openclaw mcp probe cognopolis     # подключился и отдаёт 5 инструментов: get_goal, get_character, get_map, move, gather
```

У подключённого сервера имена инструментов могут приезжать с префиксом (например, `cognopolis__get_goal`) — модель видит их в своей схеме и разберётся; скилл ссылается на короткие имена как на подсказку.

### 4. Поставить скилл лесоруба

Скопируйте папку скилла в workspace агента, чтобы OpenClaw подхватил его:

```bash
cp -r skills/cognopolis-woodcutter ~/.openclaw/workspace/skills/
openclaw skills list       # cognopolis-woodcutter в списке
```

Скилл ([`skills/cognopolis-woodcutter/SKILL.md`](skills/cognopolis-woodcutter/SKILL.md)) — заготовка: он описывает единственный кейс «собрать N дерева» и правила мира (навигация по одной координате, авто-банк на доме, обучающие ошибки). Другие поручения агент не берёт.

### 5. Поставить поручение в ратуше

Откройте игру, зайдите в **ратушу (Town Hall)** и дайте своему жителю поручение
**«собрать N дерева» (gather / wood / target = N)**, например 20. Именно это
поручение агент прочитает инструментом `get_goal`.

Без браузера — тот же слот-поручение ставится одним запросом (подставьте свой
`character_id` и под-токен):

```bash
curl -X PUT https://kindomklaster.com/characters/<CHAR_ID>/assignment \
  -H "Authorization: Bearer <ПОД-ТОКЕН>" -H "Content-Type: application/json" \
  -d '{"type":"gather","resource":"wood","target":20}'
```

### 6. Запустить лесоруба

Два способа — начните с первого, ручного, чтобы увидеть цикл:

- **Вручную:** напишите агенту (в канал или Control UI) «поработай лесорубом» —
  сработает скилл: агент вызовет `get_goal`, найдёт поручение и будет ходить-рубить-
  носить, пока `stored.wood` не дойдёт до target, отчитываясь по факту.
- **Always-on (суть модуля):** скопируйте [`config/HEARTBEAT.example.md`](config/HEARTBEAT.example.md) в `~/.openclaw/workspace/HEARTBEAT.md` и включите пульс (`agents.defaults.heartbeat.every: "1m"`). Теперь агент сам двигает поручение на каждом тике и отвечает `HEARTBEAT_OK`, когда склад добран или поручения нет.

Закончив, верните пульс в «0m», чтобы агент не работал вхолостую.

## Запуск в Docker (альтернатива нативному `openclaw`)

Тот же лесоруб, но OpenClaw и MCP-сервер живут в одном контейнере — удобно, если не
хочется ставить `openclaw`/Node на хост. Локальная модель не обязательна: можно взять
облачную OpenAI-совместимую (пример — MiniMax).

1. **Собрать образ** (контекст — корень репо, чтобы попал `mcp-server/`):
   ```bash
   docker build -f docker/Dockerfile -t openclaw-woodcutter:local .
   ```
2. **Запустить gateway** (порт только на loopback хоста; токен gateway — через env):
   ```bash
   docker run -d --name openclaw --restart unless-stopped \
     -p 127.0.0.1:18789:18789 \
     -v "$HOME/.openclaw:/home/node/.openclaw" \
     --add-host host.docker.internal:host-gateway \
     -e OPENCLAW_GATEWAY_TOKEN="$(openssl rand -hex 24)" \
     -e OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1 \
     openclaw-woodcutter:local
   ```
   (`OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1` нужен, т.к. gateway внутри слушает
   `0.0.0.0`, а наружу открыт только на `127.0.0.1` — это безопасно.)
3. **Применить конфиг** (провайдеры, дефолт-модель, MCP-инструменты, плагины, пульс).
   Отредактируйте [`config/openclaw.docker.json5.example`](config/openclaw.docker.json5.example)
   — выберите модель, впишите под-токен, для облака ключ — затем:
   ```bash
   docker cp config/openclaw.docker.json5.example openclaw:/tmp/cfg.json5
   docker exec openclaw openclaw config patch --file /tmp/cfg.json5
   docker exec openclaw openclaw config validate
   docker restart openclaw
   ```
4. **Поставить скилл** в workspace агента и проверить инструменты:
   ```bash
   docker cp skills/cognopolis-woodcutter openclaw:/home/node/.openclaw/workspace/skills/
   docker exec openclaw openclaw skills list          # cognopolis-woodcutter → ✓ ready
   docker exec openclaw openclaw mcp probe cognopolis # 5 tools, среди них get_goal
   ```
5. **Control UI**: `http://127.0.0.1:18789/?token=<ваш OPENCLAW_GATEWAY_TOKEN>`.

Дальше — как в шагах 5–6 выше: поставьте поручение в ратуше (тот же `PUT
/characters/<CHAR_ID>/assignment`; под-токен внутри контейнера доступен как
`$COGNOPOLIS_TOKEN`) и разбудите агента — сообщением «поработай лесорубом» в Control
UI или пультом (`agents.defaults.heartbeat.every: "1m"` в конфиге + `docker restart openclaw`).

### Грабли Docker-пути (проверено)

- **Под-токен — в `mcp.servers.cognopolis.env` конфига**, НЕ в env контейнера: MCP-
  подпроцесс окружение контейнера не наследует, иначе `get_goal` вернёт `invalid_token`.
- **Слабая локальная модель блуждает** на навигации (лекция и скилл предупреждают) —
  берите модель посильнее или облако; медленной локалке поднимайте `timeoutSeconds`.
- **Плагины отключены** (`plugins.enabled: false`) — меньше «шума» слабой модели и
  короче контекст; MCP-инструменты это не затрагивает (они в `mcp.servers`).
- `openclaw gateway status` ругается на `ws://0.0.0.0` — это косметика self-probe;
  здоровье gateway смотрите по `curl http://127.0.0.1:18789/healthz`.

## Критерии приёма (проверяете сами)

- [ ] `openclaw mcp probe cognopolis` показывает подключённый сервер с 5 инструментами, среди них `get_goal`.
- [ ] Поручение «собрать N дерева» стоит в ратуше; `get_goal` его возвращает.
- [ ] Агент прочитал поручение сам (через `get_goal`), а не получил число текстом от вас.
- [ ] После работы `get_character` показывает `stored.wood >= target` — и агент заявил «выполнено» только после этого подтверждения.
- [ ] На always-on прогоне видно: тик с работой, затем тик с `HEARTBEAT_OK` (склад добран).
- [ ] Поручение другого типа (например, бой) агент **не берёт** — сообщает «умею только собирать дерево».

Артефакт для сдачи — лог/переписка, где виден вызов `get_goal`, набор дерева и финальное подтверждение по `stored.wood`, в чат курса как `[Модуль 18, ДЗ] {лог}`.

## Файлы репозитория

| Путь | Зачем |
| --- | --- |
| [`mcp-server/cognopolis_mcp_server.py`](mcp-server/cognopolis_mcp_server.py) | MCP-сервер лесоруба (14.5) + новый tool `get_goal` |
| [`mcp-server/.env-example`](mcp-server/.env-example), [`requirements.txt`](mcp-server/requirements.txt), [`README.md`](mcp-server/README.md) | токен, зависимости, запуск сервера |
| [`skills/cognopolis-woodcutter/SKILL.md`](skills/cognopolis-woodcutter/SKILL.md) | скилл-заготовка: единственный кейс «собрать дерево» + правила мира |
| [`config/openclaw.json5.example`](config/openclaw.json5.example) | фрагмент конфига для нативного `openclaw` (MCP-сервер + пульс) |
| [`config/HEARTBEAT.example.md`](config/HEARTBEAT.example.md) | чек-лист дежурного лесоруба для always-on прогона |
| [`docker/Dockerfile`](docker/Dockerfile) | образ OpenClaw + запечённый MCP-сервер (Python) для Docker-пути |
| [`config/openclaw.docker.json5.example`](config/openclaw.docker.json5.example) | полный рабочий конфиг для Docker: провайдеры (LM Studio/облако), дефолт-модель, MCP-инструменты, плагины off, пульс |

## Подводные камни

- **Мир общий и живой.** Житель стоит там, где закончил; такт зависит от действия — шаг ~1 с, добыча ~10 с, крафт десятки секунд (`character_on_cooldown` → житель ещё занят; MCP-обёртка досиживает такт сама, см. `_act`). Не сбрасывается — это настоящая игра, не мок-лес.
- **Добыто ≠ сдано.** Пока агент не вернулся на дом `(0,0)`, дерево в рюкзаке и в `stored` не считается — авто-банк только на доме (в ответе `move` поле `banked`). Прогресс меряется по `stored.wood`.
- **Добыча за раз может быть > 1** (если на складе есть топор) — сверяйте дельту `stored.wood`, а не «ровно +1» за проход.
- **`get_goal` вернул `goal: null`** — значит, в ратуше нет поручения (или оно не типа gather). Поставьте поручение (шаг 5); агент по дизайну не выдумывает себе задачу.
- **Под-токен — только в env/`.env`.** Не коммитьте `.env` и `~/.openclaw/openclaw.json` (там токен плейнтекстом). Инъекции: житель — на живом сервере, `exec`-инструментами этот скилл не пользуется, но общие правила безопасности из лекции в силе.
- **Слабая модель теряется на навигации.** Скилл велит после каждого `move` перечитывать `[x,y]` и идти по одной координате — на живой карте 7×7 это спасает; если агент блуждает, дайте модель посильнее.

## Лицензия

Код — Apache-2.0 (см. [LICENSE](LICENSE)). Мир, контракт tools и коды ошибок совпадают с модулями 11.5/14.5 и учебной игрой Cognopolis; термины (always-on, heartbeat, поручение из ратуши) — из лекции модуля 18 курса «От нуля до своих агентов».
