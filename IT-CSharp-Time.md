[Українська](CSharp-Time) · [Русский](RU-CSharp-Time) · [English](EN-CSharp-Time) · [Deutsch](DE-CSharp-Time) · [Français](FR-CSharp-Time) · [Italiano](IT-CSharp-Time) · [Español](ES-CSharp-Time) · [繁體中文](ZH-TW-CSharp-Time) · [日本語](JA-CSharp-Time) · [한국어](KO-CSharp-Time)

# Data, ora, intervalli e timer

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`DateTime` e `DateTimeOffset` descrivono la data e l'ora, `TimeSpan` l'intervallo, `DateOnly`/`TimeOnly` le singole parti. Per misurare la durata, utilizzare `Stopwatch`; L'orologio del sistema potrebbe cambiare. Il timer chiama il codice secondo un programma e non conferma gli eventi di gioco.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var delay = System.TimeSpan.FromMilliseconds(10);
await System.Threading.Tasks.Task.Delay(delay);
System.Console.WriteLine("Done");
```

Risultato:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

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

Per l'attesa asincrona periodica c'è `PeriodicTimer`. Rilascia il timer al termine dello script e trasferisci `Cancellation` a `WaitForNextTickAsync`. Una pausa nella sceneggiatura e il passaggio del tempo reale sono due cose diverse.

Documentazione ufficiale: [Data, ora, intervalli e timer - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model).

