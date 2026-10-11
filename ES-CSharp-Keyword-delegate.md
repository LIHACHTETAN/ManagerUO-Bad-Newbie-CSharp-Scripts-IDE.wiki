[Українська](CSharp-Keyword-delegate) · [Русский](RU-CSharp-Keyword-delegate) · [English](EN-CSharp-Keyword-delegate) · [Deutsch](DE-CSharp-Keyword-delegate) · [Français](FR-CSharp-Keyword-delegate) · [Italiano](IT-CSharp-Keyword-delegate) · [Español](ES-CSharp-Keyword-delegate) · [繁體中文](ZH-TW-CSharp-Keyword-delegate) · [日本語](JA-CSharp-Keyword-delegate) · [한국어](KO-CSharp-Keyword-delegate)

# C#: `delegate`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Declara un tipo de referencia invocable o un método anónimo; delegado* describe un puntero de función en código inseguro.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Twice twice = value => value * 2;
System.Console.WriteLine(twice(4));
delegate int Twice(int value);
```

Resultado:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
delegate ReturnType Name(...); / delegate(...) { ... } / delegate*<...>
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
        Transform change = value => value * 2;
        Console.WriteLine(change(4));
    }
}
public delegate int Transform(int value);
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
        Func<int, int> square = delegate(int value) { return value * value; };
        Action<string> report = text => Console.WriteLine(text);
        report(square(3).ToString());
    }
}
```

## Ejemplo 3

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
        Change increment = (ref value) => value++;
        int number = 4; increment(ref number);
        Console.WriteLine(number);
    }
}
public delegate void Change(ref int value);
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
