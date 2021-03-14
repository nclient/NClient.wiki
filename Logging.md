You can optionally specify a logger for a client. NClient does not provide a default implementation of the logger, but you can use any that implements the interface `Microsoft.Extensions.Logging.ILogger<TCategoryName>` ([see Microsoft docs](docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger-1)).

```
ILogger<IProductServiceClient> logger = ...;

IProductServiceClient client = new ClientProvider()
    .Use<IProductServiceClient>(host: new Uri("http://localhost:8080"))
    .SetDefaultHttpClientProvider()
    .WithoutResiliencePolicy(policy)
    .WithLogger(logger) // <- use logger
    .Build();
```