[Українська](CSharp-Keyword-global) · [Русский](RU-CSharp-Keyword-global) · [English](EN-CSharp-Keyword-global) · [Deutsch](DE-CSharp-Keyword-global) · [Français](FR-CSharp-Keyword-global) · [Italiano](IT-CSharp-Keyword-global) · [Español](ES-CSharp-Keyword-global) · [繁體中文](ZH-TW-CSharp-Keyword-global) · [日本語](JA-CSharp-Keyword-global) · [한국어](KO-CSharp-Keyword-global)

# C#: `global`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

El calificador global:: inicia la búsqueda desde el espacio de nombres raíz; global usando importa nombres en todos los archivos del proyecto.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Root namespace");
```

Resultado:

```text
Root namespace
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
global::System.Console / global using Namespace;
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
        global::System.Console.WriteLine("Root namespace");
    }
}
```

## Ejemplo 2: otra forma práctica

```csharp
global using System;
public static class Program { public static void Main() { Console.WriteLine("Shared import"); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).
