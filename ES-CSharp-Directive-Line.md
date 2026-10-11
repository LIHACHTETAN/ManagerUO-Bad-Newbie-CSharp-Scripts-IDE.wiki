[Українська](CSharp-Directive-Line) · [Русский](RU-CSharp-Directive-Line) · [English](EN-CSharp-Directive-Line) · [Deutsch](DE-CSharp-Directive-Line) · [Français](FR-CSharp-Directive-Line) · [Italiano](IT-CSharp-Directive-Line) · [Español](ES-CSharp-Directive-Line) · [繁體中文](ZH-TW-CSharp-Directive-Line) · [日本語](JA-CSharp-Directive-Line) · [한국어](KO-CSharp-Directive-Line)

# Visualización de posiciones iniciales.

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Cambia el número de línea y el nombre del archivo en los diagnósticos u oculta la sección del depurador. No cambia las acciones que se están realizando.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#line 100 "Original.cs"
System.Console.WriteLine("Mapped");
#line default
```

Resultado:

```text
Mapped
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
#line number "file" / #line hidden / #line default
```

## Ejemplo 1

```csharp
#line 100 "Original.cs"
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
        Console.WriteLine("Mapped");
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
        #line hidden
        int value = 3;
        #line default
        Console.WriteLine(value);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
