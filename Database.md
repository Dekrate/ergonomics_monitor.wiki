# Database

## Overview
The backend uses PostgreSQL with Flyway migrations located in `src/main/resources/db/migration`.

Default database:
- `ergonomics_db` on `localhost:5432`

## Schema (V1)
### activity_events
- `id` UUID primary key
- `user_id` UUID
- `timestamp` timestamptz
- `type` (KEYBOARD, MOUSE, SYSTEM_EVENT)
- `intensity` double
- `metadata` JSONB
- Indexes on `user_id`, `timestamp`, `type`, and `metadata`

### break_recommendations
- `id` UUID primary key
- `user_id` UUID
- `urgency` (LOW, MEDIUM, HIGH, CRITICAL)
- `duration_minutes` int
- `reason` text
- `ai_generated` boolean
- timestamps and JSONB metadata

### dashboard_metrics
- `id` UUID primary key
- `user_id` UUID
- `metric_date` date (unique per user)
- aggregated fields like `total_events`, `avg_intensity`, `productivity_score`
- timestamps and JSONB metadata

## JSONB Mapping
`metadata` fields are mapped to `Map<String, Object>` via custom R2DBC converters in `DatabaseConfig`.
