[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# asincrono, attendi, Attività è ValueTask

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`async` consente `await` all'interno di un metodo. `await` attende il completamento dell'operazione e ne prosegue l'esecuzione senza necessariamente creare un nuovo thread. `Task` rappresenta il completamento dell'operazione, `Task<T>` rappresenta il completamento e il risultato. Un metodo asincrono esegue la parte sincrona fino alla prima attesa pendente.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
async System.Threading.Tasks.Task<int> ReadAsync()
{
    await System.Threading.Tasks.Task.Delay(1);
    return 7;
}
System.Console.WriteLine(await ReadAsync());
```

Risultato:

```text
7
```

<!-- SIMPLE-CSharp-END -->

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

`Task.WhenAll` attende tutte le attività, `WhenAny` la prima completata. Le altre attività in `WhenAny` non vengono annullate automaticamente. `ValueTask` è utile in speciale API e presenta restrizioni sulla riattesa. Evitare `.Wait()` e `.Result` in una catena asincrona; aspettatevi in ​​`await`.

Documentazione ufficiale: [asincrono, attendono, Attività e ValueTask - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/).

