> Cronitor is a service for heartbeat-style monitoring of anything that can send an HTTP request. It's particularly well suited for monitoring cron jobs, Jenkins jobs, or any other scheduled task.

This is the documentation for [Cronitor](https://www.nuget.org/packages/Cronitor), the .NET client for the Cronitor API. It has two parts:
* **Telemetry**: report when your jobs run, complete or fail.
* **Management**: create, read, update and delete monitors, issues and notifications, and read a monitor's activity.

## Quick start
```
dotnet add package Cronitor
```
```c#
CronitorClient.Configure("apiKey");

using (var run = await CronitorClient.StartAsync("monitorKey"))
{
    // ... do the work
    await run.CompleteAsync();
}
```
The run is reported when it starts, and as complete when `CompleteAsync` is called. If the work throws, the run is disposed without it and reported as failed. A monitor that doesn't exist yet is created by its first event.

> `CronitorClient` used to be called `Cronitor`. That name still works but is obsolete: it shares its name with the namespace `Cronitor`, so it can only be called as `Cronitor.Cronitor`.

## Pages
**Getting started**
* [Setup](https://github.com/gonace/Cronitor/wiki/Setup): install, the static class, the .NET Generic Host and dependency injection.
* [Errors and logging](https://github.com/gonace/Cronitor/wiki/Errors-and-logging): what happens when a call fails, and how to log it.

**Telemetry** ([Telemetry API](https://cronitor.io/docs/telemetry-api))
* [Telemetry](https://github.com/gonace/Cronitor/wiki/Telemetry): run, complete, fail and tick, the using block, environments and custom commands.

**Management**
* [Monitors](https://github.com/gonace/Cronitor/wiki/Monitors) ([Monitor API](https://cronitor.io/docs/monitors-api)): list, get, create, update, clone, delete, pause and unpause.
* [Schedules and assertions](https://github.com/gonace/Cronitor/wiki/Schedules-and-assertions): the fluent builders for a monitor's schedule and assertions.
* [Schedule sync](https://github.com/gonace/Cronitor/wiki/Schedule-sync): send your jobs' schedules to Cronitor, and convert a time zone to the IANA name Cronitor expects.
* [Activity](https://github.com/gonace/Cronitor/wiki/Activity): a monitor's activity, alerts and pings.
* [Issues](https://github.com/gonace/Cronitor/wiki/Issues) ([Issues API](https://cronitor.io/docs/issues-api)): list, get, create, update and delete.
* [Notifications](https://github.com/gonace/Cronitor/wiki/Notifications) ([Notifications API](https://cronitor.io/docs/notifications-api)): list, get, create, update and delete.

**Integrations**
* [Integrations](https://github.com/gonace/Cronitor/wiki/Integrations): report Quartz.NET, Hangfire, TickerQ and Coravel jobs without any reporting code in the jobs.

## Links
* [Source code and README](https://github.com/gonace/Cronitor)
* [NuGet package](https://www.nuget.org/packages/Cronitor)
* [Cronitor API documentation](https://cronitor.io/docs)