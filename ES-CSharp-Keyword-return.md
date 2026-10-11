[Українська](CSharp-Keyword-return) · [Русский](RU-CSharp-Keyword-return) · [English](EN-CSharp-Keyword-return) · [Deutsch](DE-CSharp-Keyword-return) · [Français](FR-CSharp-Keyword-return) · [Italiano](IT-CSharp-Keyword-return) · [Español](ES-CSharp-Keyword-return) · [繁體中文](ZH-TW-CSharp-Keyword-return) · [日本語](JA-CSharp-Keyword-return) · [한국어](KO-CSharp-Keyword-return)

# C#: `return`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Termina el método o función actual; devuelve el resultado de un método que no es void.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) { return value * 2; }
System.Console.WriteLine(Double(4));
```

Resultado:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
return; / return expression; / return ref variable;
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
        Console.WriteLine(Functions.Double(4));
    }
}
public static class Functions { public static int Double(int value) { return value * 2; } }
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
        Functions.Report("");
        Functions.Report("Ready");
    }
}
public static class Functions { public static void Report(string value) { if (value.Length == 0) return; Console.WriteLine(value); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-return-statement).
