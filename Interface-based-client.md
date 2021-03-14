NClient allows you to create clients not only for ASP.NET. You can also access non ASP.NET services. To do this, you need to create an interface and additionally declare it with attributes from `NClient.InterfaceProxy.Attributes`:
```
[Api(template: "api")]
public interface IProductServiceClient : INClient
{
    [AsHttpPost(template: "products")]
    Task PostAsync([ToBody] Product product);
}
```
> :exclamation: Please note that the interface must inherit from `INClient` interface.  

Now that you have an interface for the client, you can create a client:
```
IProductServiceClient client = new AspNetClientProvider()
    .Use<IProductServiceClient >(host: new Uri("http://localhost:8080"))
    .SetDefaultHttpClientProvider()
    .WithoutResiliencePolicy()
    .Build();
```
### NClient.InterfaceProxy.Attributes
They are very similar to attributes for ASP.NET controllers. Below is a table with the existing attributes and their equivalents in the framework.
| NClient.InterfaceProxy.Attributes | Microsoft.AspNetCore.Mvc |
| --------------------------------- | ------------------------ |
| ApiAttribute | ApiControllerAttribute + RouteAttribute |
| AsHttpGetAttribute | HttpGetAttribute |
| AsHttpPostAttribute | HttpPostAttribute |
| AsHttpPutAttribute | HttpPutAttribute |
| AsHttpDeleteAttribute | HttpDeleteAttribute |
| ToQueryAttribute | FromQueryAttribute |
| ToBodyAttribute | FromBodyAttribute |
| ToRouteAttribute | FromRouteAttribute |
| ToHeaderAttribute | FromHeaderAttribute |

### Limitations
NClient attributes have some limitations:

#### Multiple attributes:
```
[AsHttpGet("weather"), AsHttpGet("weather/{date}")] // => NotSupportedNClientException
WeatherForecast GetAsync(DateTime date);
```
#### Multiple body parameters:
```
[AsHttpPost]
void Post([ToBody] WeatherForecast forecast, [ToBody] DateTime date);  // => NotSupportedNClientException
```
#### Non standard types in route template:
```
[AsHttpPost("weather/{forecast}")] // => NotSupportedNClientException
void PostAsync([ToBody] WeatherForecast forecast);
```
#### Non standard types in headers:
```
[AsHttpPost]
void Post([ToHeader] WeatherForecast forecast); // => NotSupportedNClientException
```
#### Dictionaries of non standard types in query:
```
[AsHttpGet]
void Get([ToQuery] Dictionary<int, WeatherForecast> forecasts); // => NotSupportedNClientException
```
#### Arrays of non standard types in query:
```
[AsHttpGet]
void Get([ToQuery] WeatherForecast[] forecasts); // => NotSupportedNClientException
```