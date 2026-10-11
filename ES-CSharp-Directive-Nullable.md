[Українська](CSharp-Directive-Nullable) · [Русский](RU-CSharp-Directive-Nullable) · [English](EN-CSharp-Directive-Nullable) · [Deutsch](DE-CSharp-Directive-Nullable) · [Français](FR-CSharp-Directive-Nullable) · [Italiano](IT-CSharp-Directive-Nullable) · [Español](ES-CSharp-Directive-Nullable) · [繁體中文](ZH-TW-CSharp-Directive-Nullable) · [日本語](JA-CSharp-Directive-Nullable) · [한국어](KO-CSharp-Directive-Nullable)

# contexto anulable

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Gestiona anotaciones que aceptan valores NULL y advertencias que aceptan valores NULL. No inserta comprobaciones automáticas null en tiempo de ejecución.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#nullable enable
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Resultado:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
#nullable enable / disable / restore / enable warnings / enable annotations
```

## Ejemplo 1

```csharp
#nullable enable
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
```

## Ejemplo 2

```csharp
#nullable enable annotations
#nullable enable warnings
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
        string? text = "ore";
        if (text is not null) Console.WriteLine(text.Length);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
