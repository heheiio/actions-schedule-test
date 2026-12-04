# Minimal GitHub Actions schedule test

An independent public repository for investigating scheduled workflow delivery.
It only prints the trigger type, cron expression and UTC time.
There is no checkout, third-party action, dependency, external service,
secret, user input or write permission in the workflow.

The same workflow supports push, manual dispatch and schedule events.
All evidence should be assessed by the run's **event** field.
A successful manual or push run does not establish that scheduling works.

## Initial test windows (UTC)

- 2026-12-04T15:02:00+00:00
- 2026-12-04T15:07:00+00:00
- 2026-12-04T15:12:00+00:00

Schedules may be delayed or dropped. A bounded observation without a run is not proof of an account restriction.

## Observation

No schedule event was visible as of 2026-12-04T15:20:47.777736+00:00. Push and manual results: workflow_dispatch=success (https://github.com/heheiio/actions-schedule-test/actions/runs/47359958571), push=success (https://github.com/heheiio/actions-schedule-test/actions/runs/47359301751). The root cause is not established.

The temporary date-specific schedules were replaced with a daily schedule at 15:17 UTC (23:17 Asia/Shanghai), preserving a runnable reproduction without yearly test triggers.
