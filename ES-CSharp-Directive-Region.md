[Українська](CSharp-Directive-Region) · [Русский](RU-CSharp-Directive-Region) · [English](EN-CSharp-Directive-Region) · [Deutsch](DE-CSharp-Directive-Region) · [Français](FR-CSharp-Directive-Region) · [Italiano](IT-CSharp-Directive-Region) · [Español](ES-CSharp-Directive-Region) · [繁體中文](ZH-TW-CSharp-Directive-Region) · [日本語](JA-CSharp-Directive-Region) · [한국어](KO-CSharp-Directive-Region)

# Plegado de código

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Indica áreas que el editor puede contraer. No crea un nuevo alcance y no afecta el comportamiento del tiempo de ejecución.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#region Report
int count = 3;
System.Console.WriteLine(count);
#endregion
```

Resultado:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
#region Name / #endregion
```

## Ejemplo 1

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
        #region Report
        int count = 3;
        Console.WriteLine(count);
        #endregion
    }
}
```

## Ejemplo 2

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
        Console.WriteLine(Reports.Format(5));
    }
}
public static class Reports {
#region Formatting
public static string Format(int count) => "Count=" + count;
#endregion
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
