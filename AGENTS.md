# AGENTS.md

Репозиторий содержит Docker Compose-сборку OpenCode Server: `docker-compose.yml`, `Dockerfile` и workflow автосборки образа (`.github/workflows/docker-build.yml`). `.env`, конфиги и кэш держатся за пределами репозитория или игнорируются.

## Запуск сервера

Выполнять из этой директории:

- `docker compose up -d` — старт контейнера
- `docker compose down` — остановка и удаление
- `docker compose ps` — статус
- `docker compose logs -f opencode-server` — логи
- `docker compose restart opencode-server` — применить изменения конфига
- `docker compose pull && docker compose up -d` — обновить образ до последней версии (через автосборку)

Сервер доступен на `http://localhost:4097` (порт из `.env`, внутри контейнера слушает 4096).

### ⚠️ Приоритет переменных: shell-окружение перекрывает `.env`

Compose при подстановке `${VAR}` сначала берёт значение из окружения процесса запуска и только потом из `.env`. Сессии агентов запускаются из host-процесса opencode, в окружении которого может висеть устаревший `OPENCODE_SERVER_PASSWORD` (креденшал для подключения к серверу) — из-за этого при `docker compose up -d` в контейнер попадал старый пароль вместо значения из `.env` («херня с паролями»).

Поэтому в `docker-compose.yml` все секреты и ключи передаются через `env_file: .env` — значения env_file shell-окружением НЕ перекрываются. Через `${}` интерполируются только нечувствительные вещи: `image`, `ports`, `user`, `group_add`. **Не возвращайте секреты в `environment` через `${}`.**

Проверка после пересоздания контейнера:

```bash
curl -u "opencode:<пароль из .env>" http://localhost:4097/api/info   # должно быть 200
```

Авторизация сервера — HTTP Basic (user `opencode`), пароль — ровно значение `OPENCODE_SERVER_PASSWORD` из `.env`. Файл `.home/.config/opencode/service.json` может содержать пароль старого инстанса — при локальном сервере он не используется и на авторизацию контейнерного сервера не влияет.

## Переменные окружения (`.env`)

Редактировать `.env`, не `docker-compose.yml`. Ключевые переменные:

- `UID`/`GID` — пользователь контейнера (`1000:1000`)
- `DOCKER_GID` — группа docker внутри контейнера для доступа к сокету (`971`)
- `OPENCODE_SERVER_PASSWORD` — пароль к серверу
- `OPENROUTER_API_KEY` / `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` / `OPENAI_API_KEY` — ключи LLM-провайдеров
- `OPENCODE_SERVER_PORT` / `OPENCODE_SERVER_HOST` — хост-порт и адрес (`4097` / `0.0.0.0`)
- `WORKSPACE_DIR` — хост-каталог, монтируемый в `/workspace` для индексации проектов (`/mnt/media/projects`)
- `CPU_LIMIT` / `MEM_LIMIT` — ориентиры ресурсов (не применяются compose автоматически)
- `GITHUB_USERNAME` — ваш GitHub логин для автосборки образа
- `ESP_PROJECT_DIR` — каталог проекта ESP-IDF, монтируемый в `/project` контейнера `esp-idf` (по умолчанию `/mnt/media/projects/esp32s3`)

`.env` содержит реальные секреты. Файл добавлен в `.gitignore` — не коммитить. Реальные значения лучше хранить вне рабочей папки и подключать через `--env-file` или экспорт переменных при запуске.

## MCP-серверы

Конфиг лежит в `.home/.config/opencode/opencode.json` (монтируется как `/home/node/.config/opencode/opencode.json`).

Формат для OpenCode 2.x:

```json
{
  "mcp": {
    "servers": {
      "<имя>": {
        "type": "local",
        "command": ["npx", "-y", "<пакет>"],
        "enabled": true
      },
      "<имя>": {
        "type": "remote",
        "url": "https://...",
        "enabled": true,
        "headers": { "Authorization": "Bearer {env:TOKEN}" }
      }
    }
  }
}
```

### ⚠️ Ограничения этого контейнера

Node.js/npm/npx в образ **установлены** (`Dockerfile`: `apk add nodejs npm curl`), поэтому локальные MCP-серверы через `npx -y <пакет>` теперь работают. Но внутри контейнера **нет `git`**, а каталог `.home/.config/opencode/plugins/` принадлежит root и не доступен для записи пользователю `1000` — из-за этого плагины с git-спецификацией (`... @git+https://...`) не ставятся в рантайме. Поэтому Superpowers подключён локальным каталогом (см. ниже).

Кроме того, OpenCode поддерживает только **`https://`** для удалённых MCP-серверов (`http://` отбрасывается). Локальные серверы на хосте нужно выставить через nginx-proxy-manager с HTTPS. Исключение — `npm-mcp` на `host.docker.internal:8000`, который работает по `http://`.

## Список MCP-серверов

| Сервер | Тип | URL | Статус |
|--------|-----|-----|--------|
| `context7` | remote | `https://context7.zavaruev.duckdns.org/mcp` | ✅ Работает (через NPM) |
| `search` | remote | `https://search.zavaruev.duckdns.org/mcp` | ✅ Работает (через NPM) |
| `github` | remote | `https://github.zavaruev.duckdns.org/mcp` | ✅ Работает (через NPM) |
| `npm-mcp` | remote | `http://host.docker.internal:8000/mcp` | ✅ Работает (управление NPM) |
| `orcaslicer` | remote | `http://192.168.22.102:13140/mcp` | ✅ Работает |
| `torrent-updater` | remote | `http://host.docker.internal:8020/mcp` | ✅ Работает |
| `browse` | local | `/home/node/.local/bin/browse mcp` | ✅ Работает (браузер, `OPENCODE_BROWSER_RUNTIME=auto-update`; мост `browse-relay-tcp`, сторож `scripts/browse-relay-watchdog.sh`) |
| `sentry` | remote | `https://mcp.sentry.dev/mcp` | Требует Sign in |
| `linear` | remote | `https://mcp.linear.app/mcp` | Требует Sign in |

В `docker-compose.yml` добавлено `extra_hosts: ["host.docker.internal:host-gateway"]` и DNS `192.168.22.1`.

**Автовосстановление browse после обновлений.** Watchtower обновляет контейнеры каждые 6 часов (расписание `0 0 */6 * * *` в стеке `watchtower`, см. `/mnt/media/docker-compose/watchtower/`) и рекреатит `opencode-server` — релей `browse` внутри него при этом умирает, а расширение Chrome оказывается `paired-offline`. Пользовательский systemd-таймер каждые 5 минут запускает `scripts/browse-relay-watchdog.sh`: он проверяет мост `browse-relay-tcp` (TCP к его IP в `opencode_default`), при падении пересоздаёт его, а если релея в `opencode-server` нет — поднимает `browse serve` через `docker exec -d`. Состояние и логи: `~/.local/state/browse-relay-watchdog.{log,failures}`. Сам Chrome с расширением должен быть открыт — тогда оно переподключится автоматически, повторный pairing не нужен.

Локальные серверы, которые **убраны из конфига** (исторически из-за отсутствия Node.js; сейчас Node.js есть, при необходимости можно вернуть):

- `filesystem` — `npx -y @modelcontextprotocol/server-filesystem /workspace`
- `playwright` — `npx -y @playwright/mcp@latest`
- `puppeteer` — `npx -y @modelcontextprotocol/server-puppeteer`
- `fetch` — `npx -y mcp-fetch-server`
- `git` — `npx -y @cyanheads/git-mcp-server`

Удалённые серверы, которые **убраны из конфига** (не работают с OpenCode):

- `grep` — `https://mcp.grep.app` — сервер не отвечает на MCP endpoints (все запросы возвращают 404/405/406)

Удалённые серверы (context7, search, github) работают через nginx-proxy-manager с SSL-сертификатами; `npm-mcp`, `orcaslicer` и `torrent-updater` доступны по HTTP. Прокси-хосты созданы через `npm-mcp` инструмент. `hindsight` в конфиге MCP больше нет — он подключён как плагин `hindsight-opencode2`.

## Настройка серверов через nginx-proxy-manager (NPM)

Все серверы запущены на хосте и доступны через NPM с HTTPS:

| Сервер | Порт на хосте | Домен |
|--------|--------------|-------|
| `context7` | 8011 | `context7.zavaruev.duckdns.org` |
| `search` | 8013 | `search.zavaruev.duckdns.org` |
| `github` | 8014 | `github.zavaruev.duckdns.org` |
| `hindsight` | 8888 | `hindsight.zavaruev.duckdns.org` |
| `npm-mcp` | 8000 | `npm-mcp.zavaruev.duckdns.org` (нужен прокси) |

В админке NPM (`http://<хост>:81`):
1. **Proxy Hosts → Add Proxy Host**:
   - Domain Names: `<сервер>.zavaruev.duckdns.org`
   - Scheme: `http`
   - Hostname: `host.docker.internal`
   - Port: `<порт сервера>`
   - Websockets Support: **включить**
   - SSL: запросить новый Let's Encrypt сертификат
2. Сохранить. Подождать выпуск сертификата.

## Проверка серверов

Чтобы проверить, что инструменты видны в OpenCode:
1. Откройте интерфейс OpenCode (`http://localhost:4097`)
2. Наберите `/mcp` — серверы должны показывать статус `connected`
3. В чате попробуйте запросить поиск/воспоминание — модель предложит соответствующие инструменты

Если сервер красный — создайте прокси-хост в NPM для соответствующего порта и перезапустите `docker compose restart opencode-server`.

После изменения конфига обязательно `docker compose restart opencode-server`. Проверить работу серверов можно командой `/mcp` внутри OpenCode или по логам контейнера — ошибки `malformed` означают неверный формат.

## Oh My OpenCode

Установлен и настроен в `.home/.config/opencode/opencode.json` (секция `plugins` вместе с `plugin-rtk_opencode-v2` и локальным `superpowers`) и `.home/.config/opencode/oh-my-opencode.json` (ростер агентов, категории задач, права доступа).

**Агенты:** oracle, librarian, explore
**Категории:** quick, visual-engineering, code

## Superpowers (навыки и рабочие процессы)

Подключён плагин [obra/superpowers](https://github.com/obra/superpowers) — набор навыков (brainstorming, writing-plans, test-driven-development, systematic-debugging, requesting-code-review и др.) плюс bootstrap `using-superpowers`, который заставляет модель сначала выбрать и применить нужный навык, а не сразу писать код. Исходная инструкция: <https://github.com/obra/superpowers/blob/main/docs/README.opencode.md>.

**Установка.** Версия зафиксирована по commit SHA и лежит на хосте в `.home/.config/opencode/superpowers/` (в смонтированном `.home`, то есть вне репозитория). В `opencode.json` подключён локальный путь:

```json
"plugins": [
  "oh-my-opencode@latest",
  "plugin-rtk_opencode-v2",
  "/home/node/.config/opencode/superpowers"
]
```

**Почему не `superpowers@git+https://...` из документации апстрима:**

- внутри контейнера нет `git` — git-спецификация плагина не разрешится;
- `.home/.config/opencode/plugins/` принадлежит root и не writable для uid 1000, поэтому рантайм-менеджер плагинов не сможет доустановить пакет;
- локальный зафиксированный каталог не требует сети при старте и не зависит от кэша Bun/`bun.lock` (апстрим прямо предупреждает, что обновление может не подхватиться из-за lockfile).

OpenCode 2.x принимает в `plugins` абсолютный путь к **каталогу** с `index.js`; прямой путь к `.js`-файлу отвергается.

Обновление/переустановка (на хосте, из корня проекта):

```bash
./scripts/install-superpowers.sh          # v7.0.2 по умолчанию
docker compose restart opencode-server
```

Версию и commit можно переопределить: `SUPERPOWERS_VERSION=vX.Y.Z SUPERPOWERS_COMMIT=<sha> ./scripts/install-superpowers.sh`. Скрипт проверяет наличие `index.js`, `.opencode/plugins/superpowers.js` и `skills/`, полностью заменяет каталог и выставляет владельца таким же, как у остального конфига.

**Два OpenCode-сервера.** UI/TUI обычно подключён к хостовому серверу `homeserver` (`:4096`, `HOME=/home/alexander`, конфиг `/home/alexander/.config/opencode/opencode.json`), а не к контейнеру `:4097`. Поэтому Superpowers установлен в оба конфига. Для хоста:

```bash
SUPERPOWERS_DIR=/home/alexander/.config/opencode/superpowers ./scripts/install-superpowers.sh
```

и в хостовом `opencode.json` добавлен путь `/home/alexander/.config/opencode/superpowers` в `plugins` рядом с `opencode-omniroute-auth`. OpenCode 2.3.2 подхватывает изменение `plugins` **без перезапуска** (проверено по `/api/plugin` и появлению навыков в запущенной сессии).

Проверка:

```bash
# контейнер
docker exec opencode-server opencode api get /api/plugin | grep -o '"id":"superpowers"[^}]*'
# хост (пароль берём из окружения процесса сервера, не печатаем)
PW=$(tr '\0' '\n' < /proc/$(pgrep -f 'opencode serve --hostname 0.0.0.0 --port 4096' | head -1)/environ | sed -n 's/^OPENCODE_SERVER_PASSWORD=//p')
curl -s -u "opencode:$PW" http://127.0.0.1:4096/api/plugin | grep -o '"id":"superpowers"[^}]*'
```

Ожидаемо: `superpowers` в статусе `active` с `source.type = local`. Совместная работа с oh-my-opencode/RTK и с `opencode-omniroute-auth` проверена: плагины не мешают друг другу. Приоритет навыков в V2: проект > пользовательский > superpowers, так что свои `SKILL.md` в `.opencode/skills/` или `~/.config/opencode/skills/` перекроют одноимённые.

## OmniRoute Auth (OpenCode V2)

Хостовый сервер использует `opencode-omniroute-auth` для провайдера `omniroute`. Долгое время плагин был красным (`failed` в `/api/plugin`).

**Корень проблемы:** npm-пакет `opencode-omniroute-auth@1.2.2` (последний релиз, май 2026) — V1-плагин: `export default OmniRouteAuthPlugin` (функция). OpenCode 2.3.2 требует default-export **объекта** `{ id, setup }` и падает с `Plugin must export a default definition with an id and an effect or setup function` (SchemaError at `["default"]`). Это зафиксировано в апстрим-ишуе [#51](https://github.com/Alph4d0g/opencode-omniroute-auth/issues/51). Нового релиза с V2-портом нет; готовый порт лежит в открытом PR [#54](https://github.com/Alph4d0g/opencode-omniroute-auth/pull/54) (ветка `ilya-com87:codex/opencode2-upstream`, коммит `6ec2bcf`, проверен его автором на OpenCode 2.2.4).

**Решение:** зафиксированная сборка PR #54 установлена локально в два конфига:
- хост: `/home/alexander/.config/opencode/omniroute-auth/`;
- контейнер: `.home/.config/opencode/omniroute-auth/` → внутри контейнера `/home/node/.config/opencode/omniroute-auth/`.

Ключ для контейнера лежит в `.home/.local/share/opencode/auth.json` (копия записи `omniroute` из хостового auth store, файл в `.gitignore`).

В хостовом `opencode.json`:

```jsonc
"plugins": [
  {
    "package": "/home/alexander/.config/opencode/omniroute-auth",
    "options": {
      "baseURL": "http://192.168.22.101:20128/v1",
      "apiMode": "chat"
    }
  },
  "/home/alexander/.config/opencode/superpowers"
]
```

Важно: в V2 **опции плагина задаются в entry `plugins[].options`**, а не в `provider.omniroute.options` (последнее осталось в конфиге только как запасной вариант). Ключ берётся из `~/.local/share/opencode/auth.json` → `omniroute.key` (старый V1-стор автоматически мигрирует), либо из `OMNIROUTE_API_KEY`, либо через `/connect omniroute`.

Почему локальный каталог, а не `github:`-спецификация: менеджер плагинов OpenCode 2.3.2 падает на git-зависимостях (`git dep preparation failed`, `Unrecognized flag ... in command opencode`). Локальный зафиксированный каталог обходит и эту проблему, и проблему устаревшего кэша `~/.cache/opencode/npm`.

Переустановка:

```bash
./scripts/install-omniroute-auth.sh                                    # хост
OMNIROUTE_DIR=$PWD/.home/.config/opencode/omniroute-auth bash scripts/install-omniroute-auth.sh   # контейнер
docker compose restart opencode-server
```

Для **`homepc1` (192.168.22.249)** подготовлен самодостаточный `scripts/setup-homepc1.sh`: копируется одним файлом, ставит оба зафиксированных плагина, патчит `plugins` в его `opencode.json` / `opencode.jsonc` (идемпотентно, создаёт секцию, если её нет), опционально пишет ключ в auth store и перезапускает сервер. Дефолтный `OMNIROUTE_BASE_URL` — `http://192.168.22.101:20128/v1` (на `localhost:20128` и `.102:20128` шлюз не слушает; проверено). Переменные: `OPENCODE_CONFIG_DIR`, `OMNIROUTE_BASE_URL`, `OMNIROUTE_API_KEY`, `RESTART_CMD`, `DATA_DIR`. С этой машины homepc1 недоступен по SSH (открыты только 9100/9633/6050), поэтому скрипт запускается локально на нём.

Проверка:

```bash
PW=$(tr '\0' '\n' < /proc/$(pgrep -f 'opencode serve --hostname 0.0.0.0 --port 4096' | head -1)/environ | sed -n 's/^OPENCODE_SERVER_PASSWORD=//p')
curl -s -u "opencode:$PW" http://127.0.0.1:4096/api/plugin | grep -o 'omniroute-auth[^}]*'
curl -s -u "opencode:$PW" http://127.0.0.1:4096/api/model | grep -o '"providerID":"omniroute"' | wc -l
```

Ожидаемо: `opencode-omniroute-auth` в статусе `active` (`source.type = local`) и >1000 моделей с `providerID = omniroute`. `/api/provider` показывает `settings.baseURL` и `activation: enabled`. Возможный одиночный `Failed to fetch models: 503` при первом старте — transient ответ гейтвея, следующий refresh подтягивает список.

## RTK-плагин (экономия токенов)

В конфиге подключён плагин `plugin-rtk_opencode-v2` — перед выполнением shell-команд переписывает их в `rtk ...` (например, `git status` → `rtk git status`), и RTK сжимает вывод до того, как его прочитает модель. Требует бинарник `rtk` внутри контейнера — ставится в Dockerfile из релиза [rtk-ai/rtk](https://github.com/rtk-ai/rtk) (переменная `RTK_VERSION`).

**Важно:** держать `RTK_VERSION=1.1.0`. Сборки v1.2.0+ собраны под x86-64-v3 (AVX2) и падают SIGILL на этом хосте (Xeon X5670 — Westmere, без AVX). Перед обновлением проверять бинарь на хосте: `./rtk --version && ./rtk rewrite "git status"`.

Проверка в контейнере: `docker exec opencode-server rtk --version` и `docker exec opencode-server rtk rewrite "git status"`. Статистика экономии: `docker exec opencode-server rtk gain`.

## USB-устройства в контейнере (hotplug)

Контейнер видит **все** USB-устройства хоста без `privileged`:

- `devices: /dev/bus/usb:/dev/bus/usb` — стартовый набор узлов;
- `device_cgroup_rules` для major `189/180/166/188/4` — доступ к новым узлам в рантайме;
- `group_add: 986` (`uucp`) — доступ к `ttyACM*`/`ttyUSB*` (ESP32 и т.п.).

`devices:` копирует узлы только при старте, поэтому для hotplug на хосте ставится хелпер `scripts/usb-sync.sh` и udev-правило `scripts/99-opencode-usb.rules`. Хелпер делает `mknod` внутри запущенного контейнера через `docker exec -u 0` (CAP_MKNOD есть по умолчанию), при отключении — `rm`.

Установка на хосте (требует sudo):

```bash
sudo install -m 755 scripts/usb-sync.sh /usr/local/bin/opencode-usb-sync
sudo install -m 644 scripts/99-opencode-usb.rules /etc/udev/rules.d/99-opencode-usb.rules
sudo udevadm control --reload
sudo /usr/local/bin/opencode-usb-sync resync   # после пересоздания контейнера
```

Проверка:

```bash
docker exec opencode-server ls -l /dev/bus/usb
docker exec -u 1000:1000 opencode-server sh -c 'test -w /dev/ttyACM0 && echo WRITE_OK'
```

Лог хелпера: `/var/log/opencode-usb-sync.log` (или `$TMPDIR/opencode-usb-sync.log`, если хост-каталог не writable). Переменные: `USB_CONTAINER`, `DOCKER_BIN`, `UDEVADM_BIN`, `USB_SYNC_LOG`.

**Прошивка ESP32.** В Dockerfile добавлены `python3`, `py3-pip` и `esptool==5.6.0` (`pyserial` ставится зависимостью). Проверка `docker exec opencode-server esptool version` проходит **только после пересборки и рекреата контейнера**: в образе, собранном до изменения `Dockerfile`, бинаря ещё нет (ставится в уже запущенный контейнер только вручную). Изменение `Dockerfile` попадает под фильтр workflow автосборки, поэтому `docker compose pull && docker compose up -d` подтянет обновлённый образ.

## ESP-IDF 6.0.1 (отдельный контейнер)

Полный ESP-IDF **не ставим в образ OpenCode** (там Alpine/musl, а официальный тулчейн IDF — glibc, гигабайты). Вместо этого в compose есть сервис `esp-idf` с профилем `esp`:

- база: официальный `espressif/idf:v6.0.1` (внутри Ubuntu 24.04/glibc, `IDF_PATH` и venv уже настроены Dockerfile image);
- цель: `IDF_TARGET=esp32s3` (задано в `environment` и при сборке шаблона);
- тулчейн: `xtensa-esp-elf 15.2.0_20251204` (совпадает с хостом); Python env в официальном образе — `idf6.0_py3.12_env` / Python 3.12.3, а не `idf6.0_py3.14_env` как на homepc1 — на прошивку это не влияет, это только окружение сборки;
- LVGL `9.5.0` и `esp_lvgl_port 2.9.0` зафиксированы в `esp-idf-template/main/idf_component.yml` и `dependencies.lock` (проверено в ESP Component Registry, компоненты предзагружены в образ);
- USB в контейнер пробрасывается так же, как в `opencode-server` (`/dev/bus/usb` + `device_cgroup_rules` + группа `uucp`).

Подъём (сервис спрятан за профилем, обычный `docker compose up -d` его не трогает):

```bash
docker compose --profile esp up -d --build esp-idf
```

Проект монтируется из `${ESP_PROJECT_DIR:-/mnt/media/projects/esp32s3}` в `/project`. Чтобы начать с шаблона — копируем его **из образа** (там уже `managed_components/` и `sdkconfig` под esp32s3):

```bash
docker cp esp-idf:/opt/esp-idf-template/. /mnt/media/projects/esp32s3/
docker exec -u 0 esp-idf chown -R 1000:1000 /project
docker exec esp-idf idf fullclean   # собранный в /opt путь надо пересобрать под /project
docker exec esp-idf idf build
```

Работа изнутри (обёртка `idf` исходит `$IDF_PATH/export.sh`, потому что `docker exec` не наследует переменные, которые ENTRYPOINT экспортирует в PID 1):

```bash
docker exec -it esp-idf bash                       # интерактивно
docker exec esp-idf idf --version                  # idf.py через обёртку
docker exec esp-idf idf set-target esp32s3
docker exec esp-idf idf build
docker exec esp-idf idf flash -p /dev/ttyACM0      # прошивка через проброшенный USB
docker exec esp-idf idf monitor -p /dev/ttyACM0
```

Проверка версий:

```bash
docker exec esp-idf bash -lc '. "$IDF_PATH/export.sh" >/dev/null 2>&1; idf.py --version; git -C "$IDF_PATH" describe --tags; xtensa-esp32s3-elf-gcc --version | head -1'
docker exec esp-idf sh -c 'grep -E "lvgl/lvgl|esp_lvgl_port" /project/main/idf_component.yml'
```

Первый `idf build` скачивает компоненты из реестра в `managed_components/` проекта — без сети не сработает.

## Автосборка образа

Настроен GitHub Actions (`.github/workflows/docker-build.yml`):
- Собирает образ каждый день в 3:00 по UTC
- При пуше в ветку `main` — **только если изменены `Dockerfile` или сам workflow** (фильтр `paths`): правки `docker-compose.yml`/доков не создают новый дайджест образа, чтобы watchtower не пересоздавал контейнер впустую
- При ручном запуске (`workflow_dispatch`)
- Образ пушится в `ghcr.io/<ваш-логин>/opencode-server:latest`

Чтобы использовать обновлённый образ:
```bash
docker compose pull
docker compose up -d
```

В `.env` нужно указать `GITHUB_USERNAME=<ваш-логин>`.
В настройках репозитория на GitHub (Settings → Actions → General) выберите **Read and write permissions** для Workflow permissions.

## Лучшие практики

Примонтированные каталоги (см. `docker-compose.yml`): `${WORKSPACE_DIR} → /workspace` (основное рабочее пространство, идексируется), `/mnt/media/docker-compose → /mnt/media/docker-compose` (старые compose-проекты, монтируются под тем же путём **вне** `/workspace`, чтобы не попадать в индексацию; старые проекты переносятся в `/workspace` постепенно), `.home → /home/node`, docker-сокет, `~/.gitconfig` и `~/.ssh` (ro).

- Секреты никогда не храните в репозитории. `.env` в `.gitignore`; реальные значения передавайте через `{env:ИМЯ}` / `{file:путь}` в конфиге или внешний `--env-file`.
- Не просите ИИ восстанавливать `.env` с реальными паролями — создавайте и редактируйте сами в терминале.
- Формат MCP в OpenCode 2.x: `mcp.servers.<имя>`, `command` — массив, обязательны `type` и `enabled`.
- Плагины в OpenCode 2.x задаются ключом `plugins`; локальный плагин — абсолютный путь к каталогу с `index.js`. Ключ `plugin` (V1) всё ещё распознаётся: запись `"/home/node/.hindsight/coding-agents"` реально грузит плагин `hindsight-opencode2` (проверено через `/api/plugin`). Для новых плагинов используйте `plugins`.
- Перезапускайте контейнер после изменения `opencode.json` или `.env`; хостовый сервер подхватывает изменение `plugins` без перезапуска, но после `./scripts/install-superpowers.sh` / `./scripts/install-omniroute-auth.sh` перезапуск хостового сервера перестраховывает.
- В репозитории хранится только конфигурация и инфраструктура (compose, Dockerfile, workflow, `scripts/`, конфиги OpenCode); рантайм-артефакты (`.home/.config/opencode/plugins/`, `node_modules`, кэш) и `.env` — игнорируются.

## Структура папки

```
docker-compose.yml      # основной файл
.env                    # переменные среды (gitignore, не коммитить)
.gitignore              # содержит .env
Dockerfile              # сборка образа OpenCode Server
Dockerfile.esp-idf      # сборка контейнера ESP-IDF 6.0.1 (esp32s3)
esp-idf-template/       # шаблон проекта с LVGL 9.5.0 + esp_lvgl_port 2.9.0
.github/workflows/docker-build.yml   # автосборка образа
scripts/install-superpowers.sh         # установка/обновление зафиксированного Superpowers
scripts/install-omniroute-auth.sh      # V2-порт opencode-omniroute-auth (PR #54, пин по commit)
scripts/usb-sync.sh                    # udev-хелпер: hotplug USB в контейнер
scripts/99-opencode-usb.rules          # udev-правило для этого хелпера
scripts/browse-relay-watchdog.sh       # self-heal: мост browse-relay-tcp + релей browse serve
scripts/browse-relay-watchdog.{service,timer}  # user-systemd таймер, каждые 5 минут
.home/.config/opencode/opencode.json   # MCP + LSP + plugins конфиг OpenCode
.home/.config/opencode/oh-my-opencode.json   # конфиг Oh My OpenCode
.home/.config/opencode/superpowers/    # Superpowers (пин по commit, смонтирован в контейнер)
.home/.config/opencode/plugins/        # установленные плагины (oh-my-opencode, rtk, рантайм-кэш)