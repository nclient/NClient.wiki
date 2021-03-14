A client for a ASP.NET web service can be created based on information about its controller. All you need to do is extract the interface for the controller with the controller methods you need:
```
public interface IWeatherForecastClient : INClient
{
    Task<WeatherForecast> GetAsync(DateTime date);
}

[ApiController, Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    [HttpGet]
    public async Task<WeatherForecast> GetAsync(DateTime date) =>
        new WeatherForecast(date: date, temperatureC: -25);
}
```
> :exclamation: Please note that the interface must inherit from `INClient` interface.  
 
Now that you have a controller and an interface for the client, you can create a client:
```
IWeatherForecastClient client = new AspNetClientProvider()
    .Use<IWeatherForecastClient, WeatherForecastController>(host: new Uri("http://localhost:8080"))
    .SetDefaultHttpClientProvider()
    .WithoutResiliencePolicy()
    .Build();
```
### Limitations
NClient supports most of the attributes applied to controllers, but with some limitations:
#### Multiple attributes:
```
[HttpGet("weather"), HttpGet("weather/{date}")] // => NotSupportedNClientException
public WeatherForecast GetAsync(DateTime date) { ... }
```
#### Multiple body parameters:
```
[HttpPost]
public void Post([FromBody] WeatherForecast forecast, [FromBody] DateTime date) { ... }  // => NotSupportedNClientException
```
#### Route attribute for methods:
```
[HttpPost, Route("weather")]  // => NotSupportedNClientException
public void Post([FromBody] WeatherForecast forecast) { ... }
```
#### Non standard types in route template:
```
[HttpPost("weather/{forecast}")] // => NotSupportedNClientException
public void PostAsync(WeatherForecast forecast) { ... }
```
#### Non standard types in headers:
```
[HttpPost]
public void Post([FromHeader] WeatherForecast forecast) { ... } // => NotSupportedNClientException
```
#### Dictionaries of non standard types in query:
```
[HttpGet]
public void Get([FromQuery] Dictionary<int, WeatherForecast> forecasts) { ... } // => NotSupportedNClientException
```
#### Arrays of non standard types in query:
```
[HttpGet]
public void Get([FromQuery] WeatherForecast[] forecasts) { ... } // => NotSupportedNClientException
```