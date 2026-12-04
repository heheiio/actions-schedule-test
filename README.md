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
