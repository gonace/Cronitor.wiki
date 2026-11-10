> Give monitors their schedules in Cronitor, so Cronitor alerts when a job doesn't run.

A monitor created by a job's first report has no schedule, so Cronitor alerts when the job fails but not when it doesn't run at all. `ScheduleSync` (`Cronitor.Scheduling`) sends the schedules of your jobs to Cronitor. The [integrations](https://github.com/gonace/Cronitor/wiki/Integrations#schedule-sync) for Hangfire, Quartz.NET and TickerQ use it to sync their jobs' schedules; use it yourself for jobs you schedule on your own, such as a [BackgroundService](https://github.com/gonace/Cronitor/wiki/Telemetry#backgroundservice).

* [Syncing schedules](#syncing-schedules)
* [Errors](#errors)
* [Timezone](#timezone)

## Syncing schedules
A `MonitorSchedule` holds the schedules of one monitor: its key, one or more cron expressions or intervals, and the time zone they are evaluated in. `ScheduleSync` takes an `IMonitorsClient` (see [Getting a client](https://github.com/gonace/Cronitor/wiki/Monitors#getting-a-client)) and, optionally, a logger:
```c#
using Cronitor;
using Cronitor.Scheduling;

var scheduleSync = new ScheduleSync(monitorsClient, logger);

await scheduleSync.SyncAsync(new[]
{
    new MonitorSchedule("cleanup", new[] { "every 15 minutes" }),
    new MonitorSchedule("nightly-backup", new[] { "0 3 * * *" }, CronitorTimezone.Of(TimeZoneInfo.Local)),
});
```
The monitor key is a `MonitorKey`, so a string works as is; see [Monitor keys](https://github.com/gonace/Cronitor/wiki/Monitors#monitor-keys). Leave out the time zone to keep the monitor's own, which is enough for intervals.

All schedules are sent in one request. Each monitor is sent as a job with only its schedules and time zone, so everything else on it, such as its name and alerts, is kept. A monitor that doesn't exist yet is created.

`ScheduleSync` sends the expressions as they are, so only sync a schedule that Cronitor reads the same way as your scheduler. The integrations check this for you; their READMEs list what they leave out and why.

## Errors
`SyncAsync` never throws for a failed request: it runs next to the jobs it describes, so every problem is logged instead. Cronitor rejects the whole request when it rejects one monitor, so the rejected monitors are logged with Cronitor's reason, and the others are sent once more without them. Any other error is logged, and the schedules aren't sent again.

`MonitorSchedule` throws an `ArgumentException` when it has no schedules or an empty one.

## Timezone
A monitor's schedule is evaluated in its `Timezone`, which Cronitor expects as an IANA name such as `Europe/Berlin`. `CronitorTimezone.Of()` gives the IANA name of a `TimeZoneInfo`, also on Windows, where time zones have Windows names such as `W. Europe Standard Time`:
```c#
using Cronitor.Models.Monitors;
using Cronitor.Scheduling;

var job = new Job("nightly-backup")
{
    Schedule = Schedule.Cron.Daily(hour: 3),
    Timezone = CronitorTimezone.Of(TimeZoneInfo.Local),
};
```
`Of()` throws an `ArgumentException` for a time zone without an IANA name, such as a custom one; `CronitorTimezone.TryGetIanaName()` returns false instead.
