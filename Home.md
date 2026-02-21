# Ergonomics Monitor Backend

Ergonomics Monitor is a Spring Boot backend that tracks keyboard/mouse activity on Windows, aggregates it in PostgreSQL, and produces ergonomics insights for dashboards and break notifications. It supports real-time streaming, AI-assisted analysis via Ollama, and scheduled break checks.

## Key Features
- Windows activity capture via JNA hooks
- Reactive API (Spring WebFlux + R2DBC)
- Scheduled break recommendation pipeline with pluggable strategies
- AI-assisted analysis and contextual Q&A for the dashboard
- Real-time updates via SSE and WebSocket
- Flyway-managed PostgreSQL schema

## Tech Stack
- Java 23
- Spring Boot 3.4.2 (WebFlux, R2DBC)
- PostgreSQL 16
- Flyway migrations
- Spring AI with Ollama (local LLM)

## Quick Start (Development)
- Ensure Docker and Java 23 are installed
- Start infrastructure and the app:

```bash
./start-dev.sh
```

On Windows:

```bat
start-dev.bat
```

Defaults:
- Backend: http://localhost:8081 (dev profile)
- PostgreSQL: localhost:5432
- Ollama: http://localhost:11434

## Primary API Entrypoints
- `/api/activity/recent`
- `/api/dashboard/...`
- `/api/ai/settings`
- `/api/ai/ask`

See the API page for details.
