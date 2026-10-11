[Українська](CSharp-Iterators) · [Русский](RU-CSharp-Iterators) · [English](EN-CSharp-Iterators) · [Deutsch](DE-CSharp-Iterators) · [Français](FR-CSharp-Iterators) · [Italiano](IT-CSharp-Iterators) · [Español](ES-CSharp-Iterators) · [繁體中文](ZH-TW-CSharp-Iterators) · [日本語](JA-CSharp-Iterators) · [한국어](KO-CSharp-Iterators)

# Iteratoren, Yield und asynchrone Sequenzen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Die Methode mit `yield return` gibt die Elemente so an, wie sie aufgezählt sind, `yield break` vervollständigt die Sequenz. Sein Körper beginnt normalerweise nicht beim Erstellen einer Sequenz, sondern beim Aufzählen zu arbeiten. `IAsyncEnumerable<T>` unterstützt den asynchronen Empfang von Elementen über `await foreach`.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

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

Ergebnis:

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

Geben Sie keine Sequenz außerhalb des aktiven Skripts zurück, die später auf ihr abspielbares API zugreift. Beim Aufzählen können sich die Quelldaten bereits geändert haben; `ToArray` nimmt das Foto auf.

Offizielle Dokumentation: [Iteratoren, Yield und asynchrone Sequenzen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/iterators).

