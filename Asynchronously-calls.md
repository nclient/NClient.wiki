To execute a request to the web-service asynchronously, you should define the returned type as `Task` or `Task<>`:
```C#
public interface IMyClient
{
    [GetMethod] Entity Get(int id);              // Sync call
    [GetMethod] Task<Entity> GetAsync(int id);   // Async call
    [PostMethod] void Post(Entity entity);       // Sync call
    [PostMethod] Task PostAsync(Entity entity);  // Async call
}
```