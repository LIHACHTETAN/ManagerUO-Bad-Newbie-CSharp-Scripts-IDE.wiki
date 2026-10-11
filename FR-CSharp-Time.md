[Українська](CSharp-Time) · [Русский](RU-CSharp-Time) · [English](EN-CSharp-Time) · [Deutsch](DE-CSharp-Time) · [Français](FR-CSharp-Time) · [Italiano](IT-CSharp-Time) · [Español](ES-CSharp-Time) · [繁體中文](ZH-TW-CSharp-Time) · [日本語](JA-CSharp-Time) · [한국어](KO-CSharp-Time)

# Date, heure, intervalles et minuteries

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`DateTime` et `DateTimeOffset` décrivent la date et l'heure, `TimeSpan` l'intervalle, `DateOnly`/`TimeOnly` les différentes parties. Pour mesurer la durée, utilisez `Stopwatch` ; L'horloge système peut changer. Le minuteur appelle le code selon un calendrier et ne confirme pas les événements du jeu.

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

Pour l'attente asynchrone périodique, il y a `PeriodicTimer`. Relâchez le minuteur lorsque le script est terminé et transférez `Cancellation` vers `WaitForNextTickAsync`. Une pause dans le scénario et le passage du temps réel sont deux choses différentes.

Documentation officielle : [Date, heure, intervalles et minuteries - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model).
