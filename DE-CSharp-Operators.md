[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# Operatoren und Auswertungsreihenfolge

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

| Gruppe | Operatoren |
| --- | --- |
| Arithmetik | `+ - * / % ++ --` |
| Vergleich | `== != < > <= >=` |
| Logik | `! && ||` |
| Bits | `~ & | ^ << >> >>>` |
| Aufgabe | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| Bedingungen und null | `?: ?? ?. ?[]` |
| Typen und Objekte | `is as typeof sizeof new default` |
| Zugriffe und Reichweiten | `. [] ^ ..` |

Bei der Ganzzahldivision wird der Bruchteil verworfen. `&&` und `||` werten den zweiten Operanden nur bei Bedarf aus. Klammern machen die Reihenfolge des Ausdrucks deutlich. `&` und `|` können auch auf `bool` angewendet werden, wobei beide Operanden ausgewertet werden.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(2 + 3 * 4);
System.Console.WriteLine((2 + 3) * 4);
```

Ergebnis:

```text
14
20
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = 50;
int maximum = 100;
bool shouldWait = maximum > 0 && hp * 100 / maximum < 60;
string state = shouldWait ? "low" : "ready";
UO.Print(state);
```

```csharp
int flags = 0b0010;
flags |= 0b0100;
bool hasFlag = (flags & 0b0100) != 0;
UO.Print($"Mask={flags}, enabled={hasFlag}");
```

Offizielle Dokumentation: [Operatoren und Evaluierung – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).

