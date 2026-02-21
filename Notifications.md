# Notifications

## Pipeline
`BreakNotificationService` orchestrates the analysis and notification flow. It runs on a schedule, evaluates strategies, and sends the first recommendation through all configured notifiers.

## Throttling
Notifications are throttled to at most one every 10 minutes.

## Notifiers
- Windows Tray: `WindowsNativeNotifier` uses system tray messages.
- Logging: `LoggingNotifier` writes a structured message to logs.

Configuration:
- `ergonomics.notifications.windows.enabled`
- `ergonomics.notifications.log-only.enabled`
