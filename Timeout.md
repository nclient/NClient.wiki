The client builder allows you to set a common timeout for all requests. To do this, you will need the `WithTimeout` method:
```C#
IMyClient myClient = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host: "http://localhost:8080")
    .WithTimeout(TimeSpan.FromMinutes(1))
    .Build();
```
If you want to set a timeout for a specific request, you need to use a cancellation token (See [cancellation section](https://github.com/nclient/NClient/wiki/Cancellation)).