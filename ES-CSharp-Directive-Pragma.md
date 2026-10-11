[Українська](CSharp-Directive-Pragma) · [Русский](RU-CSharp-Directive-Pragma) · [English](EN-CSharp-Directive-Pragma) · [Deutsch](DE-CSharp-Directive-Pragma) · [Français](FR-CSharp-Directive-Pragma) · [Italiano](IT-CSharp-Directive-Pragma) · [Español](ES-CSharp-Directive-Pragma) · [繁體中文](ZH-TW-CSharp-Directive-Pragma) · [日本語](JA-CSharp-Directive-Pragma) · [한국어](KO-CSharp-Directive-Pragma)

# Gestión de diagnósticos.

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

La desactivación/restauración de advertencias cambia las advertencias seleccionadas. suma de comprobación especifica la suma de comprobación de la información de depuración de la fuente generada.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#pragma warning disable CS0168
int unused;
#pragma warning restore CS0168
System.Console.WriteLine("Ready");
```

Resultado:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
#pragma warning disable CODE / restore CODE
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
        #pragma warning disable CS0168
        int unused;
        #pragma warning restore CS0168
        Console.WriteLine("Ready");
    }
}
```

## Ejemplo 2

```csharp
#pragma checksum "Generated.cs" "{8829d00f-11b8-4213-878b-770e8597ac16}" "00112233445566778899AABBCCDDEEFF"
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
        Console.WriteLine("Source mapped");
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
