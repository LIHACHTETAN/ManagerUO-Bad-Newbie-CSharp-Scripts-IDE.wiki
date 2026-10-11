[Українська](CSharp-Keyword-bool) · [Русский](RU-CSharp-Keyword-bool) · [English](EN-CSharp-Keyword-bool) · [Deutsch](DE-CSharp-Keyword-bool) · [Français](FR-CSharp-Keyword-bool) · [Italiano](IT-CSharp-Keyword-bool) · [Español](ES-CSharp-Keyword-bool) · [繁體中文](ZH-TW-CSharp-Keyword-bool) · [日本語](JA-CSharp-Keyword-bool) · [한국어](KO-CSharp-Keyword-bool)

# C#: `bool`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Tipo booleano con dos valores: true y false.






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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool).
