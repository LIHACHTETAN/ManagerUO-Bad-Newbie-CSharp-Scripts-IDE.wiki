[Українська](CSharp-Time) · [Русский](RU-CSharp-Time) · [English](EN-CSharp-Time) · [Deutsch](DE-CSharp-Time) · [Français](FR-CSharp-Time) · [Italiano](IT-CSharp-Time) · [Español](ES-CSharp-Time) · [繁體中文](ZH-TW-CSharp-Time) · [日本語](JA-CSharp-Time) · [한국어](KO-CSharp-Time)

# Datum, Uhrzeit, Intervalle und Timer

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

`DateTime` und `DateTimeOffset` beschreiben Datum und Uhrzeit, `TimeSpan` das Intervall, `DateOnly`/`TimeOnly` die einzelnen Teile. Um die Dauer zu messen, verwenden Sie `Stopwatch`; Die Systemuhr kann sich ändern. Der Timer ruft den Code nach einem Zeitplan ab und bestätigt keine Spielereignisse.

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

Für periodisches asynchrones Warten gibt es `PeriodicTimer`. Lassen Sie den Timer los, wenn das Skript abgeschlossen ist, und übertragen Sie `Cancellation` an `WaitForNextTickAsync`. Eine Pause im Drehbuch und der Ablauf von Echtzeit sind zwei verschiedene Dinge.

Offizielle Dokumentation: [Datum, Uhrzeit, Intervalle und Timer – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model).
