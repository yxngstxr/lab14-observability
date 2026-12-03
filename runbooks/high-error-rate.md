# Runbook: HighErrorRate

**What it means:** more than 2% of requests return 5xx for 1 minute (and traffic is above 0.5 req/s).

**Impact:** some users get errors on /api/orders. Severity: page.

## What to check, in order
1. Grafana "lab14 - RED" -> panel "Errors - 5xx ratio": when did it start, is it growing?
2. Which route and which status? In Prometheus:
   `sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))`
3. What do the failing requests say? In Loki (Grafana -> Explore):
   `{service="lab14-app"} | json | status >= 500`
   `sum by (status) (count_over_time({service="lab14-app"} | json [5m]))`
4. Take one `request_id` from an error line and find the whole request:
   `{service="lab14-app"} |= "<request_id>"`
5. Was anything changed recently (deploy, config, `POST /chaos`)? Look for `chaos changed` in the logs.

## How to fix
- Bad config / chaos switch: `curl -s -X POST "localhost:8000/chaos?error_rate=0"`
- Bad release: roll back to the previous image and `docker compose up -d lab14-app`
- Dependency down ("database timeout"): check the database, then the app.
- Check: the 5xx ratio panel goes back to 0, `[RESOLVED] HighErrorRate` in the webhook.

## Escalation
Not fixed in 15 minutes -> the app owner (Ваше Имя), then the instructor / team lead.
