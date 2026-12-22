[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 con esempi

[Guida pratica](IT-CSharp-Language-Manual) · [Guida pratica](IT-CSharp-Practical-Guide) · [API del gioco](IT-Runtime-API-Alphabetical-Index)

Gli esempi richiedono C# 14 e .NET 10. Salva ogni blocco come file `.cs` separato. In un progetto SDK, imposta `LangVersion` se deve rimanere costante dopo gli aggiornamenti. Il compilatore Roslyn incluso nel motore determina la sintassi disponibile.

- [Membri di estensione](IT-CSharp-14-Examples#extension-members)
- [Assegnazione condizionale con ?.](IT-CSharp-14-Examples#conditional-assignment)
- [nameof con tipi generici aperti](IT-CSharp-14-Examples#nameof-generics)
- [Inferenza del tipo con ReadOnlySpan](IT-CSharp-14-Examples#span-inference)
- [Modificatori dei parametri lambda](IT-CSharp-14-Examples#lambda-parameters)
- [Proprietà che usano field](IT-CSharp-14-Examples#field-backed-properties)
- [Costruttori ed eventi parziali](IT-CSharp-14-Examples#partial-members)
- [Assegnazione composta personalizzata](IT-CSharp-14-Examples#compound-operators)
- [Applicazioni SDK basate su file](IT-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Membri di estensione

Un blocco `extension` aggiunge proprietà calcolate o metodi a un tipo esistente. L’esempio richiede un array non vuoto. Per modificare lo stato del tipo, usa la sua API. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Esempio breve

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

Output

```text
6
```

### Esempio dettagliato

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

Output

```text
8
```

<a id="conditional-assignment"></a>

## Assegnazione condizionale con ?.

Usala con un ricevitore facoltativo. Se il ricevitore è `null`, il lato destro viene saltato. Usa una verifica esplicita se la sua assenza richiede un’azione o un messaggio. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Esempio breve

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

Output

```text
0
```

### Esempio dettagliato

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

Output

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof con tipi generici aperti

Usa `nameof` per le etichette che devono seguire il nome durante un refactoring. Per un tipo aperto con due parametri, lascia entrambe le posizioni in `<,>` vuote. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Output

```text
List
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Output

```text
Dictionary
```

<a id="span-inference"></a>

## Inferenza del tipo con ReadOnlySpan

Un metodo generico con `ReadOnlySpan<T>` può ricevere un array senza copiarlo. Il compilatore deduce `T` da `int[]`. Passa dati non vuoti, perché il metodo legge il primo elemento. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Output

```text
1
```

### Esempio dettagliato

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Output

```text
3
```

<a id="lambda-parameters"></a>

## Modificatori dei parametri lambda

Il delegato fornisce i tipi dei parametri. `out` resta visibile e mostra che la lambda assegna un valore. Dichiara il tipo del delegato se non è deducibile dal contesto. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Esempio breve

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Output

```text
5
```

### Esempio dettagliato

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

Output

```text
3
```

<a id="field-backed-properties"></a>

## Proprietà che usano field

Usa `field` per una breve verifica o normalizzazione nel setter. Il compilatore crea il campo di supporto. Un campo esplicito può essere più chiaro per regole che coinvolgono valori diversi. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Esempio breve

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

Output

```text
0
```

### Esempio dettagliato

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

Output

```text
100
```

<a id="partial-members"></a>

## Costruttori ed eventi parziali

Se un tipo è diviso tra più file, per esempio tramite un generatore, separa dichiarazione e implementazione. L’implementazione dell’evento definisce `add` e `remove`. Per un tipo piccolo i membri normali sono spesso più semplici. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Esempio breve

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

Output

```text
1
```

### Esempio dettagliato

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

Output

```text
7
```

<a id="compound-operators"></a>

## Assegnazione composta personalizzata

Un operatore di istanza `+=` può indicare un accumulatore che cambia intenzionalmente lo stato. Usa un metodo con un nome se l’effetto dell’operazione può sorprendere. Il comportamento degli operatori deve essere prevedibile. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Esempio breve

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

Output

```text
2
```

### Esempio dettagliato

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

Output

```text
8
```

<a id="file-based"></a>

## Applicazioni SDK basate su file

Usa questo formato per una piccola utilità da console. Salva il blocco in `Example.cs` ed esegui `dotnet run --file Example.cs -- 12`. `#:property` configura la build SDK. Il motore prevede un flusso `.csx` separato per gli script di gioco. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Esempio breve

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Output

```text
4
```

### Esempio dettagliato

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Output

```text
Cells: 12
```
