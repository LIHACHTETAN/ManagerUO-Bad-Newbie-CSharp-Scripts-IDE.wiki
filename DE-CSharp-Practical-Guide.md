[Українська](CSharp-Practical-Guide) · [Русский](RU-CSharp-Practical-Guide) · [English](EN-CSharp-Practical-Guide) · [Deutsch](DE-CSharp-Practical-Guide) · [Français](FR-CSharp-Practical-Guide) · [Italiano](IT-CSharp-Practical-Guide) · [Español](ES-CSharp-Practical-Guide) · [繁體中文](ZH-TW-CSharp-Practical-Guide) · [日本語](JA-CSharp-Practical-Guide) · [한국어](KO-CSharp-Practical-Guide)

# C#-Konstrukte in der Praxis auswählen

[Praxisleitfaden](DE-CSharp-Language-Manual) · [Funktionen von C# 14](DE-CSharp-14-Examples) · [Spiel-API](DE-Runtime-API-Alphabetical-Index)

Das passende Konstrukt richtet sich nach den Daten und der Dauer der Operation. Jedes Beispiel lässt sich als eigene .NET-10-Datei `.cs` ausführen. Verwenden Sie für Spielaktionen in `.csx` die API der aktiven Sitzung.

- [Eine Zahl einlesen](DE-CSharp-Practical-Guide#validated-input)
- [Aktion anhand des Zustands wählen](DE-CSharp-Practical-Guide#state-pattern)
- [Mengen und Wörterbücher](DE-CSharp-Practical-Guide#state-collections)
- [Eine LINQ-Momentaufnahme erstellen](DE-CSharp-Practical-Guide#query-snapshot)
- [Mit Abbruch warten](DE-CSharp-Practical-Guide#async-cancellation)
- [Besitz eines Streams verwalten](DE-CSharp-Practical-Guide#resource-ownership)
- [Records und JSON](DE-CSharp-Practical-Guide#structured-data)

<a id="validated-input"></a>

## Eine Zahl einlesen

Verwenden Sie `TryParse` für Konfigurationswerte und Benutzereingaben. Geben Sie für Maschinendaten eine Kultur an. `checked` erkennt einen Überlauf, wenn der Zahlenumbruch sonst einen Fehler verbergen könnte. [Eine Zahl einlesen](DE-CSharp-Conversions)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count);
```

Ausgabe

```text
12
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.Globalization;

string input = "42";
if (!int.TryParse(input, NumberStyles.None, CultureInfo.InvariantCulture, out int amount))
    throw new ArgumentException("Expected a non-negative whole number.");

int remaining = checked(amount - 7);
Console.WriteLine(remaining);
```

Ausgabe

```text
35
```

<a id="state-pattern"></a>

## Aktion anhand des Zustands wählen

Ein switch-Ausdruck passt, wenn ein Zustand genau ein Ergebnis liefert. Die Arme werden der Reihe nach geprüft. Für mehrere Aktionen oder Änderungen am Spielzustand sind explizite Prüfungen mit `if` oder der switch-Anweisung geeignet. [Aktion anhand des Zustands wählen](DE-CSharp-Patterns)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
int retries = 4;
string action = retries switch { >= 3 => "skip", _ => "try" };
System.Console.WriteLine(action);
```

Ausgabe

```text
skip
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

var step = new Step(Completed: false, Attempts: 2);
string decision = step switch
{
    { Completed: true } => "done",
    { Attempts: >= 3 } => "skip",
    _ => "retry"
};
Console.WriteLine(decision);

sealed record Step(bool Completed, int Attempts);
```

Ausgabe

```text
retry
```

<a id="state-collections"></a>

## Mengen und Wörterbücher

Ein `HashSet<T>` eignet sich für Teilmengenprüfungen und eindeutige IDs. Ein `Dictionary<TKey, TValue>` ordnet jedem Schlüssel einen Wert zu. Eine `List<T>` bewahrt die Reihenfolge und erlaubt Duplikate. [Mengen und Wörterbücher](DE-CSharp-Collections)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
using System.Collections.Generic;

var ids = new HashSet<int> { 2, 2, 3 };
System.Console.WriteLine(ids.Count);
```

Ausgabe

```text
2
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

var visited = new HashSet<int>();
var amounts = new Dictionary<int, int>();
foreach (int id in new[] { 4, 8, 4 })
{
    if (visited.Add(id))
        amounts[id] = id * 2;
}
Console.WriteLine($"{amounts.Count}, {amounts[8]}");
```

Ausgabe

```text
2, 16
```

<a id="query-snapshot"></a>

## Eine LINQ-Momentaufnahme erstellen

Eine `Where`-Abfrage liest ihre Quelle bei jeder Aufzählung. Nutzen Sie `ToArray()`, wenn spätere Berechnungen einen bestimmten Datenstand benötigen. Für einen einzigen Durchlauf ist ein zusätzliches Array meist überflüssig. [Eine LINQ-Momentaufnahme erstellen](DE-CSharp-LINQ)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
using System.Linq;

int[] snapshot = new[] { 2, 8 }.Where(n => n > 2).ToArray();
System.Console.WriteLine(snapshot[0]);
```

Ausgabe

```text
8
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;
using System.Linq;

var values = new List<int> { 4, 7, 9 };
var query = values.Where(value => value >= 7);
int[] snapshot = query.ToArray();
values.Add(11);
Console.WriteLine($"{snapshot.Length}, {query.Count()}");
```

Ausgabe

```text
2, 3
```

<a id="async-cancellation"></a>

## Mit Abbruch warten

Übergeben Sie das Token an asynchrone Operationen mit Abbruchunterstützung. Fangen Sie einen Abbruch an einer Grenze ab, an der Sie sauber beenden können. Für Wartezeiten in Spielskripten verwenden Sie `WaitAsync` der Engine. [Mit Abbruch warten](DE-CSharp-Cancellation)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("done");
```

Ausgabe

```text
done
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.Threading;
using System.Threading.Tasks;

using var cancel = new CancellationTokenSource();
cancel.Cancel();
try
{
    await Task.Delay(200, cancel.Token);
}
catch (OperationCanceledException) when (cancel.IsCancellationRequested)
{
    Console.WriteLine("cancelled");
}
```

Ausgabe

```text
cancelled
```

<a id="resource-ownership"></a>

## Besitz eines Streams verwalten

Eine `using var`-Deklaration gibt die Ressource am Ende des Gültigkeitsbereichs frei. Bei einem ausgeliehenen Stream hält `leaveOpen: true` den ursprünglichen Stream nach dem Schreiben geöffnet. [Besitz eines Streams verwalten](DE-CSharp-Resources)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
using var stream = new System.IO.MemoryStream();
stream.WriteByte(42);
System.Console.WriteLine(stream.Length);
```

Ausgabe

```text
1
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.IO;

using var stream = new MemoryStream();
using (var writer = new StreamWriter(stream, leaveOpen: true))
{
    writer.Write("oak");
}
Console.WriteLine(stream.Length);
```

Ausgabe

```text
3
```

<a id="structured-data"></a>

## Records und JSON

Ein Record eignet sich für kleine Datenmodelle wie Routenparameter. Prüfen Sie nach der Deserialisierung auf `null` und auf Ihre eigenen Datenregeln. Auch strukturell gültiges JSON kann unzulässige Werte enthalten. [Records und JSON](DE-CSharp-Files-JSON)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
using System.Text.Json;

System.Console.WriteLine(JsonSerializer.Serialize(new { Count = 2 }));
```

Ausgabe

```text
{"Count":2}
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.Text.Json;

var original = new StepData("east", 6);
string json = JsonSerializer.Serialize(original);
var restored = JsonSerializer.Deserialize<StepData>(json)
    ?? throw new InvalidOperationException("Missing step data.");
Console.WriteLine($"{restored.Direction}, {restored.Cells}");

sealed record StepData(string Direction, int Cells);
```

Ausgabe

```text
east, 6
```
