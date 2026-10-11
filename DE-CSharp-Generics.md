[Українська](CSharp-Generics) · [Русский](RU-CSharp-Generics) · [English](EN-CSharp-Generics) · [Deutsch](DE-CSharp-Generics) · [Français](FR-CSharp-Generics) · [Italiano](IT-CSharp-Generics) · [Español](ES-CSharp-Generics) · [繁體中文](ZH-TW-CSharp-Generics) · [日本語](JA-CSharp-Generics) · [한국어](KO-CSharp-Generics)

# Generics und Typbeschränkungen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Ein generischer Typ oder eine generische Methode empfängt Typparameter, zum Beispiel `T`. Der Compiler prüft Aufrufe dieser Typen. Einschränkungen `where` beschreiben die notwendigen Eigenschaften: Basistyp, Schnittstelle, `class`, `struct`, `notnull`, `unmanaged` oder zugänglicher Konstruktor `new()`.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) => value;
System.Console.WriteLine(Echo(7));
System.Console.WriteLine(Echo("ore"));
```

Ergebnis:

```text
7
ore
```

<!-- SIMPLE-CSharp-END -->

```csharp
T FirstOrFallback<T>(IReadOnlyList<T> values, T fallback)
{
    return values.Count > 0 ? values[0] : fallback;
}

int first = FirstOrFallback(new[] { 10, 20 }, 0);
UO.Print(first.ToString());
```

```csharp
sealed class Store<T> where T : notnull
{
    private readonly HashSet<T> values = new();
    public bool Add(T value) => values.Add(value);
    public int Count => values.Count;
}

var store = new Store<string>();
store.Add("self");
UO.Print(store.Count.ToString());
```

`in` und `out` für generische Schnittstellen und Delegaten drücken Kontravarianz und Kovarianz aus; Dies ist eine andere Verwendung von Wörtern als die Parameter der Methode `in`/`out`. Sie geben gültige Konvertierungen kompatibler Referenztypen an.

Offizielle Dokumentation: [Typgenerika und -einschränkungen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics).

