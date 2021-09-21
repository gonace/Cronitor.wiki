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
```c#
```

### Get
```c#
```

### Create
```c#
```

### Update
```c#
```

### Delete
```c#
```

### Activities
```c#
```

### Alerts
```c#
```

### Pings
```c#
```