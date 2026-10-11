[Українська](CSharp-Keyword-args) · [Русский](RU-CSharp-Keyword-args) · [English](EN-CSharp-Keyword-args) · [Deutsch](DE-CSharp-Keyword-args) · [Français](FR-CSharp-Keyword-args) · [Italiano](IT-CSharp-Keyword-args) · [Español](ES-CSharp-Keyword-args) · [繁體中文](ZH-TW-CSharp-Keyword-args) · [日本語](JA-CSharp-Keyword-args) · [한국어](KO-CSharp-Keyword-args)

# C#: `args`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Parámetro string[] implícito del programa de nivel superior. En un Main normal, dicho nombre de parámetro es una convención, no una palabra obligatoria.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(args.Length == 0 ? "No arguments" : args[0]);
```

Resultado:

```text
No arguments
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
string[] args / top-level args
```

## Ejemplo 1: forma básica

```csharp
using System; Console.WriteLine(args.Length > 0 ? args[0] : "No arguments");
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
        for (int i = 0; i < args.Length; i++) Console.WriteLine($"{i}:{args[i]}");
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements#args).
