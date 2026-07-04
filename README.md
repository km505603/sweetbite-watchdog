# sweetbite-watchdog

Внешний uptime-мониторинг sweetbite.ru на GitHub Actions (репо публичное —
Actions бесплатны и безлимитны; секреты недоступны в логах и форках).

Каждые ~5 минут проверяет:
- `https://sweetbite.ru` (фронт; 2xx/3xx = ок)
- `https://api.sweetbite.ru/health` (живость API)
- `https://api.sweetbite.ru/health/db` (готовность Postgres)

При переходе **up → down** и **down → up** шлёт сообщение в Telegram
(`@cakes_ru_alerts_bot` → chat 189007084). Состояние между прогонами —
в Actions cache, поэтому алерт приходит один раз на переход, без спама.

Секрет: `TG_BOT_TOKEN` (Settings → Secrets → Actions).

Ручной тест: Actions → uptime-watchdog → Run workflow → `test_alert: true`.

Нюансы GitHub cron: интервал не гарантирован точно (обычно 5–10 минут);
cron живёт только на default-ветке; без активности в репо 60 дней GitHub
усыпляет schedule — от этого ежемесячный keepalive-коммит в самом workflow.

Внутренний мониторинг (Grafana/Loki/Prometheus на VM) — см. umbrella-репо
`cakes`, `docs/observability.md`. Этот сторож — внешняя страховка на случай,
когда лежит вся VM вместе с мониторингом.
