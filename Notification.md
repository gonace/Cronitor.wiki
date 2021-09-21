> Manage notification lists.

## Usage
```c#
public class SomeClass
{
    private readonly NotificationClient _client;

    public SomeClass()
    {
        _client = new NotificationClient("apiKey");
    }

    public void SomeMethod()
    {
        # Find all notification templates
        _client.Find();
        #  Find all notification templates asynchronous
        _client.FindAsync();


        # Get a notification templates
        _client.Get("name");
        # Get a notification templates asynchronous
        _client.GetAsync("name");


        # Create a notification template
        _client.Create(request);
        # Create a notification template asynchronous
        _client.CreateAsync(request);


        # Update a notification template
        _client.Update(request);
        # Update a notification template asynchronous
        _client.UpdateAsync(request);


        # Delete a notification template
        _client.Delete(request);
        # Delete a notification template asynchronous
        _client.DeleteAsync(request);
    }
}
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