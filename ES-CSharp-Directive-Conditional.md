[Українська](CSharp-Directive-Conditional) · [Русский](RU-CSharp-Directive-Conditional) · [English](EN-CSharp-Directive-Conditional) · [Deutsch](DE-CSharp-Directive-Conditional) · [Français](FR-CSharp-Directive-Conditional) · [Italiano](IT-CSharp-Directive-Conditional) · [Español](ES-CSharp-Directive-Conditional) · [繁體中文](ZH-TW-CSharp-Directive-Conditional) · [日本語](JA-CSharp-Directive-Conditional) · [한국어](KO-CSharp-Directive-Conditional)

# Compilación condicional

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Selecciona partes del código fuente durante la compilación por símbolos, no por variables de tiempo de ejecución.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Resultado:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
#if FEATURE
// code
#elif OTHER
// other code
#else
// fallback
#endif
```

## Ejemplo 1

```csharp
#define FEATURE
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
        #if FEATURE
        Console.WriteLine("Feature enabled");
        #else
        Console.WriteLine("Fallback");
        #endif
    }
}
```

## Ejemplo 2

```csharp
#define SECOND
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
        #if FIRST
        Console.WriteLine("First");
        #elif SECOND
        Console.WriteLine("Second");
        #else
        Console.WriteLine("Neither");
        #endif
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
