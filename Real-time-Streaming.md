# Real-time Streaming

## Server-Sent Events (SSE)
- Endpoint: `GET /api/dashboard/stream/{userId}`
- Produces `text/event-stream`
- Emits a structured map with `type`, `timestamp`, `userId`, and current metrics

## WebSocket
- Path: `/ws/activity`
- Enabled by `ergonomics.websocket.enabled`

### Message Types
- `WELCOME` with connection metadata
- `HEARTBEAT` every 30 seconds
- `DASHBOARD_UPDATE` broadcast from `DashboardService`

### Client Input
- `PING` triggers a `PONG` response
- `SUBSCRIBE` and `UNSUBSCRIBE` are accepted for future channel logic
