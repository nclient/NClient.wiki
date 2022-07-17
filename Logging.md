To log information about the execution of the request, the status of responses and errors, you can set a logger or logger factory for a client:
```C#
ILogger<IMyClient> logger = ...;

IMyClient client = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host: "http://localhost:8080")
    .WithLogging(logger)
    .Build();
```

> ⚠️ NClient uses structured logging, so use a logger that supports structured logging and scopes to get complete information in the logs.