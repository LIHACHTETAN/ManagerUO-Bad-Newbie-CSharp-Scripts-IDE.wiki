[Українська](CSharp-Keyword-true) · [Русский](RU-CSharp-Keyword-true) · [English](EN-CSharp-Keyword-true) · [Deutsch](DE-CSharp-Keyword-true) · [Français](FR-CSharp-Keyword-true) · [Italiano](IT-CSharp-Keyword-true) · [Español](ES-CSharp-Keyword-true) · [繁體中文](ZH-TW-CSharp-Keyword-true) · [日本語](JA-CSharp-Keyword-true) · [한국어](KO-CSharp-Keyword-true)

# C#: `true`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un verdadero literal booleano.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

Resultado:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
bool ready = true; bool stopped = false;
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
        bool ready = true; bool stopped = false;
        Console.WriteLine(ready && !stopped);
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
        bool[] flags = [true, false, true];
        int enabled = flags.Count(value => value == true);
        Console.WriteLine(enabled);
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
        Flag value = new(true);
        if (value) Console.WriteLine("Enabled");
    }
}
public readonly record struct Flag(bool Enabled) { public static bool operator true(Flag value) => value.Enabled; public static bool operator false(Flag value) => !value.Enabled; }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool).
