[Українська](CSharp-Concurrency) · [Русский](RU-CSharp-Concurrency) · [English](EN-CSharp-Concurrency) · [Deutsch](DE-CSharp-Concurrency) · [Français](FR-CSharp-Concurrency) · [Italiano](IT-CSharp-Concurrency) · [Español](ES-CSharp-Concurrency) · [繁體中文](ZH-TW-CSharp-Concurrency) · [日本語](JA-CSharp-Concurrency) · [한국어](KO-CSharp-Concurrency)

# Threads, tâches et synchronisation

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

L'asynchronie vous permet d'attendre, la concurrence vous permet de servir plusieurs tâches, le parallélisme vous permet de les exécuter simultanément. `Task.Run` adapté aux travaux informatiques ; en soi, il ne rend pas les objets de jeu thread-safe. UI et le monde du jeu doivent être servis par l'hôte API fourni.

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

`lock` protège la section synchrone, `SemaphoreSlim.WaitAsync` - attente asynchrone d'accès, `Interlocked` - opérations atomiques individuelles. Ne maintenez pas le verrou pendant un long travail externe et n'exécutez pas de tâches oubliées accédant à la session une fois le script terminé.

Documentation officielle : [Threads, tâches et synchronisation - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-scenarios).
