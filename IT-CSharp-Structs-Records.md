[Українська](CSharp-Structs-Records) · [Русский](RU-CSharp-Structs-Records) · [English](EN-CSharp-Structs-Records) · [Deutsch](DE-CSharp-Structs-Records) · [Français](FR-CSharp-Structs-Records) · [Italiano](IT-CSharp-Structs-Records) · [Español](ES-CSharp-Structs-Records) · [繁體中文](ZH-TW-CSharp-Structs-Records) · [日本語](JA-CSharp-Structs-Records) · [한국어](KO-CSharp-Structs-Records)

# Strutture, record, tuple e confronto

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`struct` — tipo di valore; `class` è un tipo di riferimento. `record` specifica un tipo con una comoda semantica di uguaglianza dei dati; `record class` e `record struct` sono possibili. `with` crea una copia del record con i membri modificati, preservando l'oggetto originale.

```csharp
record Position(int X, int Y);
var first = new Position(10, 20);
var second = first with { X = 11 };
UO.Print($"First={first}, second={second}");
```

```csharp
readonly record struct Point(int X, int Y);
var point = new Point(10, 20);
(int X, int Y) coordinates = (point.X, point.Y);
var (x, y) = coordinates;
UO.Print($"{x}, {y}");
```

Una tupla raggruppa più valori senza una dichiarazione di classe separata. I nomi dei suoi elementi migliorano la leggibilità, ma non creano un nuovo tipo indipendente. Per i tipi nativi, distinguere tra l'uguaglianza di riferimento, `Equals`, e l'operatore sovraccaricato `==`.

Documentazione ufficiale: [Strutture, record, tuple e confronto - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record).
