[Українська](CSharp-Concurrency) · [Русский](RU-CSharp-Concurrency) · [English](EN-CSharp-Concurrency) · [Deutsch](DE-CSharp-Concurrency) · [Français](FR-CSharp-Concurrency) · [Italiano](IT-CSharp-Concurrency) · [Español](ES-CSharp-Concurrency) · [繁體中文](ZH-TW-CSharp-Concurrency) · [日本語](JA-CSharp-Concurrency) · [한국어](KO-CSharp-Concurrency)

# Threads, Aufgaben und Synchronisierung

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Durch Asynchronität können Sie warten, durch Parallelität können Sie mehrere Aufgaben ausführen, durch Parallelität können Sie diese gleichzeitig ausführen. `Task.Run` geeignet für Rechenarbeiten; Es allein macht Spielobjekte nicht threadsicher. UI und die Spielwelt müssen vom bereitgestellten API-Host bedient werden.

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

`lock` schützt den synchronen Abschnitt, `SemaphoreSlim.WaitAsync` – asynchrones Warten auf Zugriff, `Interlocked` – einzelne atomare Operationen. Halten Sie bei längerer externer Arbeit keine Sperre und führen Sie keine vergessenen Aufgaben aus, indem Sie auf die Sitzung zugreifen, nachdem das Skript abgeschlossen ist.

Offizielle Dokumentation: [Threads, Aufgaben und Synchronisierung – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios).
