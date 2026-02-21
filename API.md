# API

Base path: `/api`

## Activity
- `GET /api/activity/recent`
Returns a stream of the most recent 10 activity events.

## Dashboard
- `GET /api/dashboard/metrics/{userId}`
Returns daily metrics for the specified user and date (query param `date=YYYY-MM-DD`, optional).
- `GET /api/dashboard/metrics/{userId}/range`
Returns metrics for a date range (`startDate`, `endDate`).
- `GET /api/dashboard/summary/week/{userId}`
Returns weekly summary with aggregated totals and daily metrics.
- `GET /api/dashboard/summary/month/{userId}`
Returns monthly summary.
- `GET /api/dashboard/stream/{userId}`
Server-Sent Events stream of real-time dashboard updates.
- `POST /api/dashboard/recalculate/{userId}`
Triggers manual recalculation of daily metrics.
- `GET /api/dashboard/health`
Returns system health and feature flags.
- `GET /api/dashboard/config`
Returns dashboard capabilities and endpoint hints.

## AI Settings and Q&A
- `GET /api/ai/settings`
Returns current language and supported languages.
- `PATCH /api/ai/settings`
Updates language. Payload: `{ "language": "PL" | "EN" }`.
- `POST /api/ai/ask`
Asks a question with recent activity context. Payload: `{ "userId": "...", "question": "..." }`.

## Dev Tools (dev profile only)
- `POST /api/dev/trigger-check`
Forces immediate break analysis.
- `POST /api/dev/test-notification`
Sends a test notification through configured notifiers.
- `POST /api/dev/seed-activity?intensity=5000`
Seeds simulated activity for testing.
