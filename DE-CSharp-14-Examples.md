[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 anhand von Beispielen

[Praxisleitfaden](DE-CSharp-Language-Manual) · [Praxisleitfaden](DE-CSharp-Practical-Guide) · [Spiel-API](DE-Runtime-API-Alphabetical-Index)

Diese Beispiele verwenden C# 14 und .NET 10. Speichern Sie jeden Block als eigene `.cs`-Datei. Setzen Sie in einem SDK-Projekt `LangVersion`, wenn ein SDK-Update die verwendete Sprachversion nicht ändern soll. Welche Syntax die Skript-Engine unterstützt, bestimmt der mitgelieferte Roslyn-Compiler.

- [Erweiterungsmember](DE-CSharp-14-Examples#extension-members)
- [Bedingte Zuweisung mit ?.](DE-CSharp-14-Examples#conditional-assignment)
- [nameof mit offenen generischen Typen](DE-CSharp-14-Examples#nameof-generics)
- [Typableitung für ReadOnlySpan](DE-CSharp-14-Examples#span-inference)
- [Parametermodifizierer in Lambdas](DE-CSharp-14-Examples#lambda-parameters)
- [Eigenschaften mit field](DE-CSharp-14-Examples#field-backed-properties)
- [Partielle Konstruktoren und Ereignisse](DE-CSharp-14-Examples#partial-members)
- [Benutzerdefinierte zusammengesetzte Zuweisung](DE-CSharp-14-Examples#compound-operators)
- [Dateibasierte SDK-Apps](DE-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Erweiterungsmember

Ein `extension`-Block kann einem bestehenden Typ eine berechnete Eigenschaft oder Methoden hinzufügen. Das Beispiel verlangt ein nicht leeres Array. Verwenden Sie zum Ändern des Typs seine eigene API. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(3.Twice);

public static class NumberExtensions
{
    extension(int value)
    {
        public int Twice => value * 2;
    }
}
```

Ausgabe

```text
6
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

Console.WriteLine(new[] { 4, 8, 12 }.Middle);

public static class Measurements
{
    extension(int[] values)
    {
        public int Middle => values[values.Length / 2];
    }
}
```

Ausgabe

```text
8
```

<a id="conditional-assignment"></a>

## Bedingte Zuweisung mit ?.

Verwenden Sie dies für ein optionales Objekt. Ist es `null`, wird die rechte Seite übersprungen. Setzen Sie eine explizite Prüfung ein, wenn ein fehlendes Objekt eine Aktion oder Meldung benötigt. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
Counter? counter = null;
counter?.Value = 9;
System.Console.WriteLine(counter?.Value ?? 0);

sealed class Counter
{
    public int Value { get; set; }
}
```

Ausgabe

```text
0
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

Counter? absent = null;
var present = new Counter();
int reads = 0;

absent?.Count = ++reads;
present?.Count += ++reads;
Console.WriteLine($"{reads}, {present?.Count}");

sealed class Counter
{
    public int Count { get; set; }
}
```

Ausgabe

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof mit offenen generischen Typen

Nutzen Sie `nameof` für Bezeichnungen, die beim Refaktorieren mit dem Bezeichner aktualisiert werden sollen. Für einen offenen Typ mit zwei Parametern bleiben beide Positionen in `<,>` leer. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Ausgabe

```text
List
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Ausgabe

```text
Dictionary
```

<a id="span-inference"></a>

## Typableitung für ReadOnlySpan

Eine generische Methode mit `ReadOnlySpan<T>` kann ein Array ohne Kopie übernehmen. Das Beispiel leitet `T` aus `int[]` ab. Die Methode liest das erste Element und braucht daher nicht leere Daten. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Ausgabe

```text
1
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Ausgabe

```text
3
```

<a id="lambda-parameters"></a>

## Parametermodifizierer in Lambdas

Der Delegat bestimmt die Parametertypen. `out` bleibt sichtbar und zeigt, dass das Lambda einen Wert setzt. Deklarieren Sie den Delegattyp, wenn er im Kontext nicht bestimmbar ist. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Ausgabe

```text
5
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

Measure readWidth = (text, out width) =>
{
    width = text.Length;
    return width > 0;
};
if (readWidth("oak", out int width))
    Console.WriteLine(width);

delegate bool Measure(string text, out int width);
```

Ausgabe

```text
3
```

<a id="field-backed-properties"></a>

## Eigenschaften mit field

Verwenden Sie `field` für kurze Prüfungen oder Normalisierungen im Setter. Der Compiler stellt den Speicher bereit. Bei Regeln über mehrere Werte ist ein explizites Feld oft leichter zu lesen. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
var counter = new Counter { Count = -2 };
System.Console.WriteLine(counter.Count);

sealed class Counter
{
    public int Count
    {
        get;
        set => field = System.Math.Max(0, value);
    }
}
```

Ausgabe

```text
0
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

var download = new Download { Progress = 140 };
Console.WriteLine(download.Progress);

sealed class Download
{
    public int Progress
    {
        get;
        set => field = Math.Clamp(value, 0, 100);
    }
}
```

Ausgabe

```text
100
```

<a id="partial-members"></a>

## Partielle Konstruktoren und Ereignisse

Trennen Sie Deklaration und Implementierung, wenn der Typ beispielsweise durch Codegenerierung aufgeteilt ist. Die Ereignisimplementierung definiert `add` und `remove`. In einem kleinen Typ sind gewöhnliche Member meist einfacher. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
_ = new Signal();

sealed partial class Signal
{
    public partial Signal();
}

sealed partial class Signal
{
    public partial Signal() => System.Console.WriteLine(1);
}
```

Ausgabe

```text
1
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

var meter = new Meter(7);
meter.Changed += () => Console.WriteLine(meter.Step);
meter.Raise();

sealed partial class Meter
{
    public partial Meter(int step);
    public partial event Action Changed;
    public int Step { get; }
}

sealed partial class Meter
{
    private Action? listeners;

    public partial Meter(int step) => Step = step;

    public partial event Action Changed
    {
        add => listeners += value;
        remove => listeners -= value;
    }

    public void Raise() => listeners?.Invoke();
}
```

Ausgabe

```text
7
```

<a id="compound-operators"></a>

## Benutzerdefinierte zusammengesetzte Zuweisung

Ein Instanzoperator `+=` passt zu einem Akkumulator, der seinen Zustand bewusst ändert. Verwenden Sie eine benannte Methode, wenn die Wirkung unklar ist. Operatoren sollten vorhersagbar bleiben. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Kurzes Beispiel

```csharp
// PROJECT-EXAMPLE
var sum = new Total();
sum += 2;
System.Console.WriteLine(sum.Value);

sealed class Total
{
    public int Value { get; private set; }
    public void operator +=(int number) => Value += number;
}
```

Ausgabe

```text
2
```

### Ausführliches Beispiel

```csharp
// PROJECT-EXAMPLE
using System;

var total = new WorkingTotal();
total += 8;
Console.WriteLine(total.Value);

sealed class WorkingTotal
{
    public int Value { get; private set; }
    public void operator +=(int value) => Value += value;
}
```

Ausgabe

```text
8
```

<a id="file-based"></a>

## Dateibasierte SDK-Apps

Das Format eignet sich für ein kleines Konsolenwerkzeug. Speichern Sie den Block als `Example.cs` und führen Sie `dotnet run --file Example.cs -- 12` aus. `#:property` konfiguriert den SDK-Build. Für Spielskripte gibt es den separaten Ablauf mit `.csx`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Kurzes Beispiel

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Ausgabe

```text
4
```

### Ausführliches Beispiel

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Ausgabe

```text
Cells: 12
```
