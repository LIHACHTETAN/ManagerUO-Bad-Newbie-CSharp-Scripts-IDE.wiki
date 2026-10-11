[Українська](CSharp-Async) · [Русский](RU-CSharp-Async) · [English](EN-CSharp-Async) · [Deutsch](DE-CSharp-Async) · [Français](FR-CSharp-Async) · [Italiano](IT-CSharp-Async) · [Español](ES-CSharp-Async) · [繁體中文](ZH-TW-CSharp-Async) · [日本語](JA-CSharp-Async) · [한국어](KO-CSharp-Async)

# Async, Wait, Task und ValueTask

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

`async` erlaubt `await` innerhalb einer Methode. `await` wartet auf den Abschluss des Vorgangs und setzt die Ausführung fort, ohne unbedingt einen neuen Thread zu erstellen. `Task` steht für den Abschluss des Vorgangs, `Task<T>` steht für den Abschluss und das Ergebnis. Eine asynchrone Methode führt den synchronen Teil bis zur ersten ausstehenden Wartezeit aus.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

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

Ergebnis:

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

`Task.WhenAll` wartet auf alle Aufgaben, `WhenAny` auf die erste erledigte. Andere Aufgaben unter `WhenAny` werden nicht automatisch abgebrochen. `ValueTask` ist in speziellen API nützlich und unterliegt Einschränkungen beim erneuten Warten. Vermeiden Sie `.Wait()` und `.Result` in einer asynchronen Kette; erwarten Sie in `await`.

Offizielle Dokumentation: [async, waiting, Task und ValueTask – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/).

