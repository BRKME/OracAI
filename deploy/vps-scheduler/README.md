# Внешний планировщик OracAI на VPS

## Зачем

GitHub Actions на free-tier не соблюдает расписание scheduled-воркфлоу.
Замер по 25 последовательным прогонам `lp_system.yml` (26–31.08.2026):

| | |
|---|---|
| задержка от слота | 2–114 мин, медиана ~50 |
| разрывы между прогонами | до 13.4 часа, по 5 слотов подряд пропущено |

Из-за этого утренний LP-отчёт приходил в 10:32, 08:57, 11:58 МСК вместо 7:00.

Прогоны, запущенные через `workflow_dispatch`, под эту раздачу не попадают —
GitHub стартует их за секунды. Поэтому время задаёт VPS, а GitHub выполняет.

Код остаётся в GitHub Actions: секреты (RPC, Telegram, OpenAI) никуда не
переезжают, на VPS живёт только токен на запуск воркфлоу.

## Что ставится

| юнит | время (МСК) | что запускает |
|---|---|---|
| `oracai-dispatch@regime_check.timer` | 07:40 | `regime_check.yml` |
| `oracai-lp-monitor.timer` | ежечасно в :30, 07:30–23:30 | `lp_system.yml` |

**Плановые ежедневные LP-отчёты отключены.** Утренний и вечерний таймеры
(`oracai-lp-morning.timer`, `oracai-lp-evening.timer`) больше не должны быть
включены на VPS и не устанавливаются инструкцией ниже.

`oracai-lp-monitor` продолжает проверять позиции каждый час. Он молчит,
если позиции в диапазоне, и отправляет сообщение только при выходе позиции
за диапазон более чем на 0,5%. Мониторинг работает с 07:30 до 23:30 МСК;
ночью не запускается.

`Persistent=true` — если VPS был выключен в момент срабатывания, задание
выполнится сразу после загрузки.

## Установка

Токен нужен с правом **Actions: Read and write** на репозиторий `BRKME/OracAI`.

```bash
# 1. Скрипт
sudo mkdir -p /opt/oracai-dispatch
sudo cp dispatch.sh /opt/oracai-dispatch/
sudo chmod 755 /opt/oracai-dispatch/dispatch.sh

# 2. Токен — файл читает только root
sudo tee /etc/oracai-dispatch.env >/dev/null <<'EOF'
GH_TOKEN=github_pat_ВСТАВЬ_СЮДА
GH_REPO=BRKME/OracAI
GH_REF=main
EOF
sudo chmod 600 /etc/oracai-dispatch.env

# 3. Юниты
sudo cp oracai-dispatch@.service /etc/systemd/system/
sudo cp oracai-dispatch-force@.service /etc/systemd/system/  # только для ручного force, не для таймеров
sudo cp oracai-dispatch@regime_check.timer /etc/systemd/system/
sudo cp oracai-lp-monitor.timer /etc/systemd/system/
sudo systemctl daemon-reload

# 4. Убираем ежедневные отчёты и оставляем только мониторинг
sudo systemctl disable --now oracai-lp-morning.timer oracai-lp-evening.timer
sudo systemctl enable --now oracai-lp-monitor.timer oracai-dispatch@regime_check.timer
```

## Проверка

```bash
# Проверить состояние таймеров
systemctl list-timers 'oracai-*'

# Проверить логи почасового мониторинга
journalctl -u 'oracai-dispatch@lp_system.service' -n 50 --no-pager

# Логи
journalctl -u 'oracai-dispatch@*' -n 50 --no-pager
```

`list-timers` должен показывать почасовые проверки LP с 07:30 до 23:30
МСК и проверку режима рынка в 07:40 МСК.

## Страховка

Четыре запасных GitHub cron-слота оставлены как страховка при недоступности
VPS. Они запускают тот же гейт в `lp_system.py`: если позиция вышла за
порог 0,5%, будет отправлен алерт; регулярные отчёты не рассылаются.

Эти запасные проверки не заменяют мониторинг VPS, но дают дополнительный
шанс обнаружить выход позиции из диапазона при отказе внешнего планировщика.

## Обслуживание

Токен протухает — при истечении `dispatch.sh` вернёт HTTP 401 и запишет это
в journal. Обновить: отредактировать `/etc/oracai-dispatch.env`, перезапуск
демона не нужен, файл читается при каждом запуске.
