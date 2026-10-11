[Українська](CSharp-Keyword-checked) · [Русский](RU-CSharp-Keyword-checked) · [English](EN-CSharp-Keyword-checked) · [Deutsch](DE-CSharp-Keyword-checked) · [Français](FR-CSharp-Keyword-checked) · [Italiano](IT-CSharp-Keyword-checked) · [Español](ES-CSharp-Keyword-checked) · [繁體中文](ZH-TW-CSharp-Keyword-checked) · [日本語](JA-CSharp-Keyword-checked) · [한국어](KO-CSharp-Keyword-checked)

# C#: `checked`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Habilita la comprobación de desbordamiento de aritmética de enteros y las conversiones correspondientes en su contexto léxico.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
try { System.Console.WriteLine(checked(value + 1)); }
catch (System.OverflowException) { System.Console.WriteLine("Overflow"); }
```

Resultado:

```text
Overflow
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
checked(expression) / checked { ... }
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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
    }
}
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
