[Українська](CSharp-Concurrency) · [Русский](RU-CSharp-Concurrency) · [English](EN-CSharp-Concurrency) · [Deutsch](DE-CSharp-Concurrency) · [Français](FR-CSharp-Concurrency) · [Italiano](IT-CSharp-Concurrency) · [Español](ES-CSharp-Concurrency) · [繁體中文](ZH-TW-CSharp-Concurrency) · [日本語](JA-CSharp-Concurrency) · [한국어](KO-CSharp-Concurrency)

# Потоки, задачи и синхронизация

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Асинхронность позволяет ожидать, конкурентность — обслуживать несколько работ, параллелизм — выполнять их одновременно. `Task.Run` подходит для вычислительной работы; сам по себе он не делает игровые объекты потокобезопасными. UI и игровой мир должны обслуживаться предусмотренным API хоста.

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

`lock` защищает синхронный участок, `SemaphoreSlim.WaitAsync` — асинхронное ожидание доступа, `Interlocked` — отдельные атомарные операции. Не держите блокировку во время длительной внешней работы и не запускайте забытые задачи, обращающиеся к сессии после завершения сценария.

Официальная документация: [Потоки, задачи и синхронизация — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios).
