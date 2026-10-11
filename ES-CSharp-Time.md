[Українська](CSharp-Time) · [Русский](RU-CSharp-Time) · [English](EN-CSharp-Time) · [Deutsch](DE-CSharp-Time) · [Français](FR-CSharp-Time) · [Italiano](IT-CSharp-Time) · [Español](ES-CSharp-Time) · [繁體中文](ZH-TW-CSharp-Time) · [日本語](JA-CSharp-Time) · [한국어](KO-CSharp-Time)

# Fecha, hora, intervalos y temporizadores.

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

`DateTime` y `DateTimeOffset` describen la fecha y la hora, `TimeSpan` el intervalo, `DateOnly`/`TimeOnly` las partes individuales. Para medir la duración, utilice `Stopwatch`; El reloj del sistema puede cambiar. El cronómetro llama al código según un cronograma y no confirma los eventos del juego.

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

Para la espera asíncrona periódica existe `PeriodicTimer`. Suelte el cronómetro cuando se complete el script y transfiera `Cancellation` a `WaitForNextTickAsync`. Una pausa en el guión y el paso del tiempo real son dos cosas distintas.

Documentación oficial: [Fecha, hora, intervalos y temporizadores - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model).
