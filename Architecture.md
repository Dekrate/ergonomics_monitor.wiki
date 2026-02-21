# Architecture

## High-Level Components
- Activity Monitor: Windows JNA hooks capture keyboard and mouse events and aggregate them into `ActivityEvent` records.
- Persistence: R2DBC repositories store events and pre-aggregated metrics in PostgreSQL; Flyway manages schema migrations.
- Analysis: Break recommendations are produced by pluggable strategies (heuristic and AI).
- Notifications: Break recommendations are delivered through configured notifiers (Windows tray or logging).
- Dashboard: Daily metrics and summaries are computed and cached for dashboard use.
- Streaming: Real-time updates are provided through SSE and WebSocket.

## Data Flow
- Raw input events are buffered and aggregated into `ActivityEvent` records.
- Aggregated events are saved to PostgreSQL and reused for analysis and dashboards.
- Break analysis runs on a schedule and emits recommendations.
- Recommendations are pushed to notification adapters.
- Dashboard endpoints and streams deliver metrics to the frontend.

## Scheduling
- Break check is scheduled with a configurable cron expression.
- AI analysis runs every 5 minutes to produce periodic insights.

## Extensibility Points
- `IntensityAnalysisStrategy`: add new break detection algorithms.
- `BreakNotifier`: add new delivery channels (email, Slack, mobile push).
