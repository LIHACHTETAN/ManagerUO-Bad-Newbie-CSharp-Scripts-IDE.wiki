[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# async, wait, Task et ValueTask

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`async` autorise `await` au sein d'une méthode. `await` attend la fin de l'opération et continue l'exécution sans nécessairement créer un nouveau thread. `Task` représente l'achèvement de l'opération, `Task<T>` représente l'achèvement et le résultat. Une méthode asynchrone exécute la partie synchrone jusqu'à la première attente en attente.

```csharp
async Task<int> CalculateAsync(int value)
{
    await WaitAsync(10);
    return value * 2;
}
int result = await CalculateAsync(21);
UO.Print(result.ToString());
```

```csharp
Task<int> FirstAsync() => Task.FromResult(2);
Task<int> SecondAsync() => Task.FromResult(3);
int[] results = await Task.WhenAll(FirstAsync(), SecondAsync());
UO.Print(results.Sum().ToString());
```

`Task.WhenAll` attend toutes les tâches, `WhenAny` la première terminée. Les autres tâches sous `WhenAny` ne sont pas annulées automatiquement. `ValueTask` est utile dans le API spécial et a des restrictions sur la nouvelle attente. Évitez `.Wait()` et `.Result` dans une chaîne asynchrone ; attendu dans `await`.

Documentation officielle : [async, wait, Task et ValueTask - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/).
