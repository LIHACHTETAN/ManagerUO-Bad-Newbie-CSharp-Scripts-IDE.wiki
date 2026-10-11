[Українська](CSharp-Time) · [Русский](RU-CSharp-Time) · [English](EN-CSharp-Time) · [Deutsch](DE-CSharp-Time) · [Français](FR-CSharp-Time) · [Italiano](IT-CSharp-Time) · [Español](ES-CSharp-Time) · [繁體中文](ZH-TW-CSharp-Time) · [日本語](JA-CSharp-Time) · [한국어](KO-CSharp-Time)

# Date, time, intervals and timers

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

`DateTime` and `DateTimeOffset` describe the date and time, `TimeSpan` the interval, `DateOnly`/`TimeOnly` the individual parts. To measure duration, use `Stopwatch`; The system clock may change. The timer calls the code on a schedule and does not confirm game events.

```csharp
var started = System.Diagnostics.Stopwatch.StartNew();
await WaitAsync(100);
UO.Print($"Elapsed: {started.ElapsedMilliseconds} ms");
```

```csharp
DateTimeOffset now = DateTimeOffset.UtcNow;
TimeSpan interval = TimeSpan.FromSeconds(2);
UO.Print($"UTC: {now:O}; interval: {interval.TotalMilliseconds} ms");
```

For periodic async wait there is `PeriodicTimer`. Release the timer when the script completes and transfer `Cancellation` to `WaitForNextTickAsync`. A pause in the script and the passage of real time are two different things.

Official documentation: [Date, time, intervals and timers - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model).
