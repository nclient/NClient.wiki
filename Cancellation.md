# Cancellation
To cancel the request, you should pass a cancellation token to the method. The token must be the last parameter and must not have attributes:
```C#
public interface IMyClient
{
    [GetMethod] Task<Entity> GetAsync(int id, CancellationToken cancellationToken);
}

...

var cancellationTokenSource = new CancellationTokenSource();
cancellationTokenSource.CancelAfter(3500);
var entity = await myClient.GetAsync(id: 1, cancellationTokenSource.Token);
```