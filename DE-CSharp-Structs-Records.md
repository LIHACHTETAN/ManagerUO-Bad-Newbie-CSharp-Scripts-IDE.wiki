[Українська](CSharp-Structs-Records) · [Русский](RU-CSharp-Structs-Records) · [English](EN-CSharp-Structs-Records) · [Deutsch](DE-CSharp-Structs-Records) · [Français](FR-CSharp-Structs-Records) · [Italiano](IT-CSharp-Structs-Records) · [Español](ES-CSharp-Structs-Records) · [繁體中文](ZH-TW-CSharp-Structs-Records) · [日本語](JA-CSharp-Structs-Records) · [한국어](KO-CSharp-Structs-Records)

# Strukturen, Datensätze, Tupel und Vergleich

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

`struct` – Werttyp; `class` ist ein Referenztyp. `record` gibt einen Typ mit praktischer Datengleichheitssemantik an; `record class` und `record struct` sind möglich. `with` erstellt eine Kopie des Datensatzes mit den geänderten Mitgliedern und behält dabei das ursprüngliche Objekt bei.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var original = new Item("ore", 1);
var copy = original with { Count = 3 };
System.Console.WriteLine($"{original.Count}:{copy.Count}");
record Item(string Name, int Count);
```

Ergebnis:

```text
1:3
```

<!-- SIMPLE-CSharp-END -->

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

Ein Tupel gruppiert mehrere Werte ohne separate Klassendeklaration. Seine Elementnamen verbessern die Lesbarkeit, erzeugen jedoch keinen unabhängigen neuen Typ. Unterscheiden Sie bei nativen Typen zwischen Referenzgleichheit `Equals` und dem überladenen Operator `==`.

Offizielle Dokumentation: [Strukturen, Datensätze, Tupel und Vergleich – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record).

