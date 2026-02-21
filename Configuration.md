# Configuration

Configuration is driven by `application.yml` and profile overrides such as `application-dev.yml`.

## Core Spring Settings
- `spring.r2dbc.url`, `spring.r2dbc.username`, `spring.r2dbc.password`
Reactive database connection for PostgreSQL.
- `spring.datasource.*`
JDBC settings used by Flyway.
- `spring.flyway.*`
Migration settings (locations, baseline, validation).
- `spring.ai.ollama.base-url`
Ollama API endpoint.
- `spring.ai.ollama.chat.model`
LLM model name.

## Ergonomics Settings
- `ergonomics.break-check.cron`
Cron schedule for break analysis.
- `ergonomics.notifications.windows.enabled`
Enables Windows tray notifications.
- `ergonomics.notifications.log-only.enabled`
Enables log-only notifier.
- `ergonomics.websocket.enabled`
Enables WebSocket streaming.
- `ergonomics.websocket.path`
WebSocket path (default `/ws/activity`).
- `ergonomics.dashboard.metrics.cache-duration-minutes`
Cache hint for dashboard metrics.
- `ergonomics.dashboard.metrics.max-events-per-query`
Safety limit for queries.
- `ergonomics.ai.default-language`
Default AI language (`EN` or `PL`).
- `ergonomics.security.allowed-origins`
CORS allow-list for `/api/**`.

## Development Profile Overrides
- `server.port=8081`
- `ergonomics.break-check.cron="0 */15 * * * *"`
- Debug logging for R2DBC, Spring AI, and WebClient
