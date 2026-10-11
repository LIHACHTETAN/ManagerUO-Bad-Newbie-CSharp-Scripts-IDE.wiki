[Українська](CSharp-Time) · [Русский](RU-CSharp-Time) · [English](EN-CSharp-Time) · [Deutsch](DE-CSharp-Time) · [Français](FR-CSharp-Time) · [Italiano](IT-CSharp-Time) · [Español](ES-CSharp-Time) · [繁體中文](ZH-TW-CSharp-Time) · [日本語](JA-CSharp-Time) · [한국어](KO-CSharp-Time)

# 日期、時間、間隔和計時器

[手冊C#](ZH-TW-CSharp-Language-Manual) · [範例UO](ZH-TW-Runtime-API-Alphabetical-Index)

`DateTime` 和 `DateTimeOffset` 描述日期和時間，`TimeSpan` 間隔，`DateOnly`/`TimeOnly` 各個部分。要測量持續時間，請使用`Stopwatch`；系統時鐘可能會改變。計時器依時間表呼叫程式碼，並不確認遊戲事件。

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

對於週期性非同步等待，有`PeriodicTimer`。腳本完成後釋放計時器並將`Cancellation`傳送到`WaitForNextTickAsync`。劇本中的停頓和現實時間的流逝是兩件不同的事情。

官方文件：[日期、時間、間隔和計時器 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model)。
