[Українська](CSharp-Keyword-in) · [Русский](RU-CSharp-Keyword-in) · [English](EN-CSharp-Keyword-in) · [Deutsch](DE-CSharp-Keyword-in) · [Français](FR-CSharp-Keyword-in) · [Italiano](IT-CSharp-Keyword-in) · [Español](ES-CSharp-Keyword-in) · [繁體中文](ZH-TW-CSharp-Keyword-in) · [日本語](JA-CSharp-Keyword-in) · [한국어](KO-CSharp-Keyword-in)

# C#: `in`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

En el parámetro pasa un enlace de solo lectura; establece contravarianza en la declaración genérica; en foreach y LINQ separa el elemento de la secuencia.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(in int value) => value * 2;
int count = 3;
System.Console.WriteLine(Double(in count));
```

Resultado:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
Method(in value) / interface IConsumer<in T> / foreach (var x in items)
```

## Ejemplo 1: forma básica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Point value = new(2, 3);
        Console.WriteLine(Geometry.Sum(in value));
    }
}
public readonly record struct Point(int X, int Y);
public static class Geometry { public static int Sum(in Point value) => value.X + value.Y; }
```

## Ejemplo 2: otra forma práctica

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        IConsumer<object> broad = new Writer();
        IConsumer<string> narrow = broad;
        narrow.Accept("ore");
    }
}
public interface IConsumer<in T> { void Accept(T value); }
public class Writer : IConsumer<object> { public void Accept(object value) { Console.WriteLine(value); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in).
