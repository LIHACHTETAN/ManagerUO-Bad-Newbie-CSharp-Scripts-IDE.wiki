[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# Methoden, Parameter und lokale Funktionen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Die Methode deklariert den Ergebnistyp, den Namen und die Parameter. `void` bedeutet kein Ergebnis; andere Methoden geben einen Wert über `return` zurück. Überlastungen unterscheiden sich in den Parametern. Benannte und optionale Parameter beziehen sich auf die spezifische Methodendeklaration.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
string MakeMessage(string name, int count = 1)
{
    return $"{name}: {count}";
}
UO.Print(MakeMessage(name: "Items", count: 3));
UO.Print(MakeMessage("Attempt"));
```

```csharp
int Total(params int[] numbers) => numbers.Sum();
int value = Total(2, 3, 4);
UO.Print(value.ToString());
```

Reguläre Parameter übergeben den Wert einer Variablen; Bei einer Referenz auf ein Objekt wird die Referenz selbst kopiert. `ref` ermöglicht das Lesen und Ändern der Variablen des aufrufenden Codes, `out` erfordert die Zuweisung eines Ausgabewerts, `in` übergibt ein Argument über einen schreibgeschützten Link. Das Zurückgeben eines Ergebnisses, das Aufrufen einer Methode und deren Deklaration sind unterschiedliche Aktionen.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

Offizielle Dokumentation: [Methoden, Parameter und lokale Funktionen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

