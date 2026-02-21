# Development

## Local Infrastructure
The repository includes a `docker-compose.yml` at the project root that starts:
- PostgreSQL 16 on `localhost:5432`
- SonarQube on `localhost:9000`
- Gitea on `localhost:3030`

## Run the Backend
- Linux/macOS:

```bash
./start-dev.sh
```

- Windows:

```bat
start-dev.bat
```

The dev profile runs on port `8081`.

## Dev Tools (dev profile)
- `POST /api/dev/trigger-check`
- `POST /api/dev/test-notification`
- `POST /api/dev/seed-activity?intensity=5000`
