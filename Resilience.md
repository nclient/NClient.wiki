To make your client resilient to failures, you should specify resilience provider by using `WithResiliencePolicy` method during the client creation. By default, the provider that contains [Polly](https://github.com/App-vNext/Polly) library is used. So, you can create a policy using Polly library:
```
// Polly policy:
IAsyncPolicy policy = Policy
    .Handle<Exception>()
    .WaitAndRetryAsync(maxRetryAttempts: 3, retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)));

IProductServiceClient client = new ClientProvider()
    .Use<IProductServiceClient>(host: new Uri("http://localhost:8080"))
    .SetDefaultHttpClientProvider()
    .WithResiliencePolicy(policy)
    .Build();
```
But you can implement your provider (`IResiliencePolicyProvider`) and use it by passing it to `WithResiliencePolicy` method.