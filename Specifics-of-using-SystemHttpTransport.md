An `HttpClient` is created for each instance of a client. Keep this in mind, because the `HttpClient` has problems. Create an instance for every request and you will run into socket exhaustion. Make it a singleton and it will not respect DNS changes. The best way would be to use `IHttpClientFactory`. You can create it yourself and pass it to the builder:
```C#
IHttpClientFactory httpClientFactory = ...;

IMyClient myClient = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host)
    .UsingSystemHttpTransport(httpClientFactory)
    .Build();
```
For more fine-tuning, you can use a named `HttpClient`:
```C#
IMyClient myClient = NClientGallery.Clients.GetRest()
    .For<IMyClient>(host)
    .UsingSystemHttpTransport(httpClientFactory, httpClientName: "myHttpClient")
    .Build();
```
But perhaps the best option is to use DI extensions  (see [Dependency injection](https://github.com/nclient/NClient/wiki/Dependency-injection) section):
```C#
var serviceProvider = new ServiceCollection()
    .AddHttpClient()
    .AddNClient<IMyClient>(host: "http://localhost:8080")
    .BuildServiceProvider();

IMyClient myClient = serviceProvider.GetRequiredService<IMyClient>();
```