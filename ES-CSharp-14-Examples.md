[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 mediante ejemplos

[Guía práctica](ES-CSharp-Language-Manual) · [Guía práctica](ES-CSharp-Practical-Guide) · [API del juego](ES-Runtime-API-Alphabetical-Index)

Los ejemplos usan C# 14 y .NET 10. Guarda cada bloque en un archivo `.cs` separado. Define `LangVersion` en un proyecto SDK si necesitas fijar la versión del lenguaje tras una actualización. El compilador Roslyn incluido en el motor determina la sintaxis disponible.

- [Miembros de extensión](ES-CSharp-14-Examples#extension-members)
- [Asignación condicional con ?.](ES-CSharp-14-Examples#conditional-assignment)
- [nameof para tipos genéricos abiertos](ES-CSharp-14-Examples#nameof-generics)
- [Inferencia de tipos con ReadOnlySpan](ES-CSharp-14-Examples#span-inference)
- [Modificadores de parámetros de lambda](ES-CSharp-14-Examples#lambda-parameters)
- [Propiedades respaldadas por field](ES-CSharp-14-Examples#field-backed-properties)
- [Constructores y eventos parciales](ES-CSharp-14-Examples#partial-members)
- [Asignación compuesta definida por el usuario](ES-CSharp-14-Examples#compound-operators)
- [Aplicaciones del SDK basadas en archivos](ES-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Miembros de extensión

Un bloque `extension` añade propiedades calculadas o métodos a un tipo existente. El ejemplo exige una matriz con elementos. Para modificar el estado del tipo, usa su propia API. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Ejemplo breve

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

Salida

```text
6
```

### Ejemplo detallado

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

Salida

```text
8
```

<a id="conditional-assignment"></a>

## Asignación condicional con ?.

Sirve para un receptor opcional. Si es `null`, se omite el lado derecho. Usa una comprobación explícita cuando su ausencia requiera alguna acción o un mensaje. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Ejemplo breve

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

Salida

```text
0
```

### Ejemplo detallado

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

Salida

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof para tipos genéricos abiertos

Usa `nameof` para etiquetas que deban seguir el identificador cuando lo renombres. En un tipo abierto de dos parámetros, ambos espacios se dejan vacíos como en `<,>`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Salida

```text
List
```

### Ejemplo detallado

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Salida

```text
Dictionary
```

<a id="span-inference"></a>

## Inferencia de tipos con ReadOnlySpan

Un método genérico con `ReadOnlySpan<T>` acepta una matriz sin copiarla. El compilador infiere `T` a partir de `int[]`. Pasa datos con elementos, porque el método lee el primero. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Salida

```text
1
```

### Ejemplo detallado

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Salida

```text
3
```

<a id="lambda-parameters"></a>

## Modificadores de parámetros de lambda

El delegado proporciona los tipos de los parámetros. `out` muestra que la lambda asigna un valor. Declara el tipo delegado cuando el contexto no permita inferirlo. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Ejemplo breve

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Salida

```text
5
```

### Ejemplo detallado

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

Salida

```text
3
```

<a id="field-backed-properties"></a>

## Propiedades respaldadas por field

Usa `field` para validación o normalización breve al escribir. El compilador crea el campo de respaldo. Si una regla relaciona varios valores, un campo explícito puede ser más claro. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Ejemplo breve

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

Salida

```text
0
```

### Ejemplo detallado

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

Salida

```text
100
```

<a id="partial-members"></a>

## Constructores y eventos parciales

Separa declaración e implementación cuando un tipo esté distribuido en partes, por ejemplo, con código generado. La implementación del evento define `add` y `remove`. Los miembros normales suelen bastar para un tipo pequeño. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Ejemplo breve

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

Salida

```text
1
```

### Ejemplo detallado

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

Salida

```text
7
```

<a id="compound-operators"></a>

## Asignación compuesta definida por el usuario

Un operador de instancia `+=` sirve para un acumulador que cambia de estado. Usa un método con nombre si el efecto no es evidente. Los operadores deben tener un comportamiento predecible. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Ejemplo breve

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

Salida

```text
2
```

### Ejemplo detallado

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

Salida

```text
8
```

<a id="file-based"></a>

## Aplicaciones del SDK basadas en archivos

Usa este formato para una pequeña utilidad de consola. Guarda el bloque como `Example.cs` y ejecuta `dotnet run --file Example.cs -- 12`. `#:property` configura la compilación del SDK. El motor usa un flujo `.csx` distinto para los scripts del juego. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Ejemplo breve

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Salida

```text
4
```

### Ejemplo detallado

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Salida

```text
Cells: 12
```
