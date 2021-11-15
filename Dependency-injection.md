The `NClient.Extensions.DependencyInjection` package contains methods for adding clients to the `ServiceCollection`.
package contains the `AddNClient` extension methods:
```C#
var serviceProvider = new ServiceCollection()
    .AddHttpClient()
    .AddLogging()
    .AddNClient<IMyClient>(host: "http://localhost:8080")
    .BuildServiceProvider();
```
and `AddNClientFactory`:
```C#
var serviceProvider = new ServiceCollection()
    .AddHttpClient()
    .AddLogging()
    .AddNClientFactory()
    .BuildServiceProvider();
```