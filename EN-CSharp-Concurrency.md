[Українська](CSharp-Concurrency) · [Русский](RU-CSharp-Concurrency) · [English](EN-CSharp-Concurrency) · [Deutsch](DE-CSharp-Concurrency) · [Français](FR-CSharp-Concurrency) · [Italiano](IT-CSharp-Concurrency) · [Español](ES-CSharp-Concurrency) · [繁體中文](ZH-TW-CSharp-Concurrency) · [日本語](JA-CSharp-Concurrency) · [한국어](KO-CSharp-Concurrency)

# Threads, tasks and synchronization

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

Asynchrony allows you to wait, concurrency allows you to serve several jobs, parallelism allows you to perform them simultaneously. `Task.Run` suitable for computational work; by itself it does not make game objects thread safe. UI and the game world must be served by the provided API host.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 0;
System.Threading.Tasks.Parallel.For(0, 3, _ => System.Threading.Interlocked.Increment(ref count));
System.Console.WriteLine(count);
```

Result:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
int total = await Task.Run(() => Enumerable.Range(1, 100).Sum(), Cancellation);
UO.Print(total.ToString());
```

```csharp
using System.Collections.Concurrent;
var values = new ConcurrentDictionary<string, int>();
values.TryAdd("items", 1);
values.AddOrUpdate("items", 1, (_, old) => old + 1);
UO.Print(values["items"].ToString());
```

`lock` protects the synchronous section, `SemaphoreSlim.WaitAsync` - asynchronous wait for access, `Interlocked` - individual atomic operations. Don't hold a lock during long external work and don't run forgotten tasks accessing the session after the script has completed.

Official documentation: [Threads, tasks and synchronization - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios).

