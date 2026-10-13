> Report a scheduler's jobs to Cronitor without any reporting code in the jobs themselves.

Each integration is a separate package that hooks into a scheduler and reports every job it runs: `run` when the job starts, `complete` when it succeeds, and `fail`, with the exception's message, when it fails. Installation, setup and the details of each are in the package's README.

| Package | Scheduler | Reports | Versions |
|---|---|---|---|
| [`Cronitor.Quartz`](https://github.com/gonace/Cronitor/blob/master/Cronitor.Quartz/README.md) | [Quartz.NET](https://www.quartz-scheduler.net) | every job | 4.x for Quartz 4, 3.x for Quartz 3 |
| [`Cronitor.Hangfire`](https://github.com/gonace/Cronitor/blob/master/Cronitor.Hangfire/README.md) | [Hangfire](https://www.hangfire.io) | every recurring job | 1.x for Hangfire 1 |
| [`Cronitor.TickerQ`](https://github.com/gonace/Cronitor/blob/master/Cronitor.TickerQ/README.md) | [TickerQ](https://tickerq.net) | every cron job | 8.x, 9.x and 10.x, matching TickerQ and .NET |

Each package's major version matches its scheduler's, so pick the one for the scheduler version you use.

## What they have in common
* **Setup:** register Cronitor with `.ConfigureCronitor()` (see [Setup](https://github.com/gonace/Cronitor/wiki/Setup#dependency-injection)), then enable the integration when you add the scheduler. Hangfire can also use the static `Cronitor` class instead.
* **Monitor keys:** a job reports to the monitor whose key is the job's name: the job name in Quartz, the recurring job ID in Hangfire, the function name in TickerQ. Cronitor doesn't accept `/` in a monitor key, so a `/` in the name becomes `-`.
* **Monitors are created for you:** a monitor that doesn't exist yet is created by the job's first report.
* **Reporting never breaks a job:** if Cronitor can't be reached, the job still runs, and the error is logged.

## Without an integration
For schedulers without an integration, or jobs you run yourself, report from the job with a [using block](https://github.com/gonace/Cronitor/wiki/Telemetry#using-block).
