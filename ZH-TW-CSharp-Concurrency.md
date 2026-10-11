[Українська](CSharp-Concurrency) · [Русский](RU-CSharp-Concurrency) · [English](EN-CSharp-Concurrency) · [Deutsch](DE-CSharp-Concurrency) · [Français](FR-CSharp-Concurrency) · [Italiano](IT-CSharp-Concurrency) · [Español](ES-CSharp-Concurrency) · [繁體中文](ZH-TW-CSharp-Concurrency) · [日本語](JA-CSharp-Concurrency) · [한국어](KO-CSharp-Concurrency)

# 執行緒、任務和同步

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

非同步允許您等待，並發允許您服務多個作業，並行允許您同時執行它們。 `Task.Run`適合計算工作；它本身並不使遊戲物件線程安全。 UI和遊戲世界必須由提供的API主機提供服務。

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

`lock` 保護同步部分，`SemaphoreSlim.WaitAsync` - 非同步等待訪問，`Interlocked` - 單獨的原子操作。不要在長時間的外部工作期間保持鎖定，並且不要在腳本完成後執行訪問會話的被遺忘的任務。

官方文件：[執行緒、任務和同步 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios)。
