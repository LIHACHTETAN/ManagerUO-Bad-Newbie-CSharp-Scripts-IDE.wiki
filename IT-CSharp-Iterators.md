[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# Iteratori, sequenze di rendimento e asincrone

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Il metodo con `yield return` restituisce gli elementi così come sono enumerati, `yield break` completa la sequenza. Il suo corpo di solito inizia a funzionare non durante la creazione di una sequenza, ma durante l'enumerazione. `IAsyncEnumerable<T>` supporta la ricezione asincrona di elementi tramite `await foreach`.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Collections.Generic.IEnumerable<int> Numbers()
{
    yield return 1;
    yield return 2;
}
foreach (int value in Numbers()) System.Console.WriteLine(value);
```

Risultato:

```text
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
IEnumerable<int> Range(int count)
{
    for (int i = 0; i < count; i++) yield return i;
}
foreach (int value in Range(3))
{
    UO.Print(value.ToString());
}
```

```csharp
async IAsyncEnumerable<int> Ticks()
{
    for (int i = 0; i < 3; i++)
    {
        await WaitAsync(10);
        yield return i;
    }
}
await foreach (int tick in Ticks())
{
    UO.Print($"Tick={tick}");
}
```

Non restituire una sequenza al di fuori dello script attivo che accederà successivamente al suo riproducibile API. Durante l'enumerazione, i dati di origine potrebbero essere già cambiati; `ToArray` cattura la foto.

Documentazione ufficiale: [Iteratori, rendimento e sequenze asincrone - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators).

