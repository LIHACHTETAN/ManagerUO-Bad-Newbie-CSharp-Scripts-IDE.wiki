[Українська](CSharp-Types) · [Русский](RU-CSharp-Types) · [English](EN-CSharp-Types) · [Deutsch](DE-CSharp-Types) · [Français](FR-CSharp-Types) · [Italiano](IT-CSharp-Types) · [Español](ES-CSharp-Types) · [繁體中文](ZH-TW-CSharp-Types) · [日本語](JA-CSharp-Types) · [한국어](KO-CSharp-Types)

# Alle eingebauten Typen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

| Geben Sie | ein Ziel |
| --- | --- |
| `bool` | Boolescher Wert |
| `byte`, `sbyte`, `short`, `ushort` | Kleine ganze Zahlen |
| `int`, `uint`, `long`, `ulong` | Vorzeichenbehaftete und vorzeichenlose Ganzzahlen |
| `nint`, `nuint` | Gibt die Größe eines Prozesszeigers | ganzzahlig an
| `float`, `double` | Gleitkommazahlen |
| `decimal` | Dezimalberechnungen |
| `char` | Codeeinheit UTF-16 |
| `string` | Unveränderlicher Text |
| `object` | Gemeinsamer Basistyp |
| `dynamic` | Verknüpfen von Vorgängen zur Laufzeit |

Zu den Werttypen gehören Zahlen, `bool`, `char`, Strukturen und Aufzählungen. Klassen, Arrays, Strings, Schnittstellen und Delegaten sind Referenztypen. Durch die Zuweisung zu einer Struktur wird deren Wert kopiert. Eine Referenzzuweisung kann zwei Variablen mit einem Objekt belassen.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
string name = "Ore";
bool ready = true;
System.Console.WriteLine($"{name}:{count}:{ready}");
```

Ergebnis:

```text
Ore:3:True
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
double fraction = hp / 100.0;
decimal price = 12.50m;
string text = $"HP={hp}, fraction={fraction:F2}, price={price}";
UO.Print(text);
```

`var` leitet den Typ vom Anfangsausdruck ab; Es handelt sich nicht um einen separaten dynamischen Typ. `void` bedeutet, dass es keinen Rückgabewert für die Methode gibt. `default(T)` erstellt einen Standardwert für `T`.

```csharp
var count = 3;
object boxed = count;
int restored = (int)boxed;
UO.Print(restored.ToString());
```

Offizielle Dokumentation: [Alle integrierten Typen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/built-in-types).

