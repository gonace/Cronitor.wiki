> Report a scheduler's jobs to Cronitor without any reporting code in the jobs themselves.

Each integration is a separate package that hooks into a scheduler and reports its jobs: `run` when the job starts, `complete` when it succeeds, and `fail`, with the exception's message, when it fails. Installation, setup and the details of each are in the package's README.

| Package | Scheduler | Reports | Versions |
|---|---|---|---|
| [`Cronitor.Quartz`](https://github.com/gonace/Cronitor/blob/master/Cronitor.Quartz/README.md) | [Quartz.NET](https://www.quartz-scheduler.net) | every job | 4.x for Quartz 4, 3.x for Quartz 3 |
| [`Cronitor.Hangfire`](https://github.com/gonace/Cronitor/blob/master/Cronitor.Hangfire/README.md) | [Hangfire](https://www.hangfire.io) | every recurring job | 1.x for Hangfire 1 |
| [`Cronitor.TickerQ`](https://github.com/gonace/Cronitor/blob/master/Cronitor.TickerQ/README.md) | [TickerQ](https://tickerq.net) | every cron job | 8.x, 9.x and 10.x, matching TickerQ and .NET |
| [`Cronitor.Coravel`](https://github.com/gonace/Cronitor/blob/master/Cronitor.Coravel/README.md) | [Coravel](https://docs.coravel.net) | every job scheduled with `ScheduleWithCronitor` | 6.x for Coravel 6 |

Each package's major version matches its scheduler's, so pick the one for the scheduler version you use.

## What they have in common
* **Setup:** register Cronitor with `.ConfigureCronitor()` (see [Setup](https://github.com/gonace/Cronitor/wiki/Setup#dependency-injection)), then enable the integration when you add the scheduler. Hangfire can also use the static `CronitorClient` instead. With Coravel, you also choose which jobs are reported, by scheduling them with `ScheduleWithCronitor<TJob>()` instead of `Schedule<TJob>()`.
* **Monitor keys:** a job reports to the monitor whose key is the job's name: the job name in Quartz, the recurring job ID in Hangfire, the function name in TickerQ, the job's class name in Coravel. Cronitor doesn't accept `/` in a monitor key, so a `/` in the name becomes `-`, and whitespace at either end is removed. In Quartz, Hangfire and TickerQ, a job whose name still breaks Cronitor's [rules for keys](https://github.com/gonace/Cronitor/wiki/Telemetry#events), such as one longer than 100 characters, isn't reported or synced, and the reason is logged. In Coravel, a class name longer than 100 characters throws when the job is scheduled.
* **Keys you choose:** a key you give Quartz's `WithCronitorMonitorKey()` or Coravel's `ScheduleWithCronitor()` is used exactly as given, so it must follow the rules for keys; it throws when the job is configured if it doesn't.
* **Monitors are created for you:** a monitor that doesn't exist yet is created by the job's first report. It has no schedule until you add [schedule sync](#schedule-sync) or set one yourself.
* **Deploys and restarts don't fail a monitor:** a job the scheduler cancels because the application stops isn't reported as failed. Its run is [abandoned](https://github.com/gonace/Cronitor/wiki/Telemetry#using-block) with the message `The service went offline`, so the monitor keeps its state, and Cronitor keeps the run open until the job runs again. A job cancelled for any other reason still fails, except a Hangfire job deleted while it runs, which is abandoned with `The job was aborted`. The job has to stop when its cancellation token is cancelled, and Quartz only cancels running jobs on shutdown when it's set up to; the README of each package has the details.
* **Reporting never breaks a job:** if Cronitor can't be reached, the job still runs, and the error is logged.

## Schedule sync
A monitor created by a job's first report has no schedule, so Cronitor alerts when the job fails but not when it doesn't run at all. Schedule sync gives each monitor the schedules of its job. It's opt-in, and needs dependency injection with `.ConfigureCronitor()`.

Once the application has started, the schedules are sent to Cronitor in one request, in the background. Only the schedules and time zone are set; everything else on the monitor, such as its name and alerts, is kept. Jobs added later get their schedules at the next start. A schedule is only synced when Cronitor reads it exactly as the scheduler does; one it would read differently isn't synced, and the reason is logged.

### Hangfire
Add `AddCronitorHangfireScheduleSync()` next to `AddHangfireServer()`. Each recurring job in Hangfire's storage is synced with its cron expression and time zone. See [Schedules](https://github.com/gonace/Cronitor/blob/master/Cronitor.Hangfire/README.md#schedules) for which expressions are synced.

### Quartz.NET
Add `AddCronitorQuartzScheduleSync()` next to `AddQuartzHostedService()`. Each job is synced with the schedules of its triggers, in every scheduler: a cron trigger with its own time zone, and a simple trigger that repeats forever as an interval. Paused triggers are left out. See [Schedules](https://github.com/gonace/Cronitor/blob/master/Cronitor.Quartz/README.md#schedules) for which triggers are synced.

### TickerQ
Add `AddCronitorTickerQScheduleSync()` after `AddTickerQ()`; it throws if TickerQ isn't registered yet. Each function is synced with its enabled cron tickers, in TickerQ's `SchedulerTimeZone`. See [Schedules](https://github.com/gonace/Cronitor/blob/master/Cronitor.TickerQ/README.md#schedules) for which expressions are synced.

### Coravel
Coravel has no schedule sync yet. Give its monitors a schedule in the Cronitor dashboard, or send it yourself with [ScheduleSync](https://github.com/gonace/Cronitor/wiki/Schedule-sync).

## Without an integration
For schedulers without an integration, or jobs you run yourself, report from the job with a [using block](https://github.com/gonace/Cronitor/wiki/Telemetry#using-block). For a `BackgroundService` that repeats its work in a loop, see [BackgroundService](https://github.com/gonace/Cronitor/wiki/Telemetry#backgroundservice). To give their monitors a schedule, see [Schedule sync](https://github.com/gonace/Cronitor/wiki/Schedule-sync).
