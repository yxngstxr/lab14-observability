# Runbook: AppDown

**What it means:** Prometheus cannot scrape lab14-app (`up == 0`), or there are no targets at all (`absent(up)`), for 30s.

**Impact:** the service is unavailable to all users. Severity: page (wake someone up).

## What to check, in order
1. Prometheus -> Status -> Target health: is `lab14-app` DOWN? What is the error (connection refused, timeout)?
2. Is the container running?
   `docker compose ps lab14-app`
3. Why did it stop? Read the last lines of its logs:
   `docker compose logs --tail=50 lab14-app`
   or in Loki: `{service="lab14-app"}` for the last 15 min
4. Does it answer locally?
   `curl -s localhost:8000/healthz`

## How to fix
- Container stopped: `docker compose start lab14-app`
- Container crashes on start: fix the error from the logs, roll back to the previous image, then `docker compose up -d lab14-app`
- Check: `up{job="lab14-app"} == 1` in Prometheus, `[RESOLVED] AppDown` in the webhook.

## Escalation
Not fixed in 15 minutes -> the app owner (Ваше Имя), then the instructor / team lead.
