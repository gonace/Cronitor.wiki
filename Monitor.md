> Configure and-, modify monitors, and view monitor activity (telemetry events and alerts).

## Usage
```c#
public class SomeClass
{
    private readonly MonitorClient _client;

    public SomeClass()
    {
        _client = new MonitorClient("apiKey");
    }

    public void SomeMethod()
    {
        # Find all monitors
        _client.Find(int page = 1);
        _client.Find(request);
        #  Find all monitors asynchronous
        _client.FindAsync(int page = 1);
        _client.FindAsync(request);


        # Get a monitor
        _client.Get("key");
        # Get a monitor asynchronous
        _client.GetAsync("key");


        # Create a monitor
        _client.Create(request);
        # Create a monitor asynchronous
        _client.CreateAsync(request);


        # Update a monitor
        _client.Update(request);
        # Update a monitor asynchronous
        _client.UpdateAsync(request);


        # Delete a monitor
        _client.Delete("key");
        # Delete a monitor asynchronous
        _client.DeleteAsync("key");


        # Delete activities for a monitor
        _client.Activities("key");
        # Delete activities for a monitor asynchronous
        _client.ActivitiesAsync("key");


        # Delete alerts for a monitor
        _client.Alerts("key");
        # Delete alerts for a monitor asynchronous
        _client.AlertsAsync("key");


        # Delete pings for a monitor
        _client.Pings("key");
        # Delete pings for a monitor asynchronous
        _client.PingsAsync("key");
    }
}
```

### Find
> Find will return a paged list of monitors

#### Response
```json
{
  "version": "2020-10-01",
  "monitors": [
    {},
    {}
  ],
  "page": 1,
  "total_monitor_count": 120,
  "page_size": 50
}
```

### Create
> When `"key"` is omitted from `new Monitor(MonitorType.Job, "name", "key")` the monitor will be created with a auto-generated key (`6` characters) based on the characters `abcdefghijkmnopqrstuvwxyzABCDEFGHJKLMNOPQRSTUVWXYZ123456790` ( e.g. `VR7t6i`).
```c#
var monitor = new Monitor(MonitorType.Job, "name")
{
    Assertions = new List<string>
    {
        "job.completes every 60 minutes",
        "metric.duration < 15min"
    },
    Platform = "SQL Maintenance Plan",
    Schedule = "30 * * * *",
    Timezone = "Europe/Stockholm",
};
var request = new CreateRequest(monitor);
_client.Create(request);
```

### Update
```c#
var monitor = new Monitor("key")
{
    Assertions = new List<string>
    {
        "job.completes every 2 hours",
        "metric.duration < 30min"
    },
    Timezone = "Europe/Stockholm"
};
var request = new UpdateRequest(monitor);
_client.Update(request);
```

### Delete
```c#
_client.Delete("key");
```

### Activities
> For detailed documentation please read, https://cronitor.io/docs/activity-api#read-activity
```c#
_client.Activities("key");
```

### Alerts
> For detailed documentation please read, https://cronitor.io/docs/activity-api#read-alert-history
```c#
_client.Alerts("key");
```

### Pings
> For detailed documentation please read, https://cronitor.io/docs/activity-api#read-ping-history
```c#
_client.Pings("key");
```