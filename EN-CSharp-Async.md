[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# async, await, task and ValueTask

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

`async` allows `await` within a method. `await` waits for the operation to complete and continues execution without necessarily creating a new thread. `Task` represents the completion of the operation, `Task<T>` represents the completion and result. An asynchronous method executes the synchronous part until the first pending wait.

```csharp
async Task<int> CalculateAsync(int value)
{
    await WaitAsync(10);
    return value * 2;
}
int result = await CalculateAsync(21);
UO.Print(result.ToString());
```

```csharp
Task<int> FirstAsync() => Task.FromResult(2);
Task<int> SecondAsync() => Task.FromResult(3);
int[] results = await Task.WhenAll(FirstAsync(), SecondAsync());
UO.Print(results.Sum().ToString());
```

`Task.WhenAll` waits for all tasks, `WhenAny` for the first completed one. Other tasks under `WhenAny` are not canceled automatically. `ValueTask` is useful in special API and has restrictions on re-waiting. Avoid `.Wait()` and `.Result` in an asynchronous chain; expect in `await`.

Official documentation: [async, await, Task and ValueTask - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/).
