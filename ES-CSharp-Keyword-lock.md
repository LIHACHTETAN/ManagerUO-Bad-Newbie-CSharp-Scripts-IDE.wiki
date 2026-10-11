[Українська](CSharp-Keyword-lock) · [Русский](RU-CSharp-Keyword-lock) · [English](EN-CSharp-Keyword-lock) · [Deutsch](DE-CSharp-Keyword-lock) · [Français](FR-CSharp-Keyword-lock) · [Italiano](IT-CSharp-Keyword-lock) · [Español](ES-CSharp-Keyword-lock) · [繁體中文](ZH-TW-CSharp-Keyword-lock) · [日本語](JA-CSharp-Keyword-lock) · [한국어](KO-CSharp-Keyword-lock)

# C#: `lock`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Ejecuta un bloque de exclusión mutua en el objeto dado o System.Threading.Lock. No permite esperar en un bloque bloqueado.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var gate = new object();
int count = 0;
lock (gate) { count++; }
System.Console.WriteLine(count);
```

Resultado:

```text
1
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
lock (gate) { ... }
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
        object gate = new(); int counter = 0;
        Parallel.For(0, 20, _ => { lock (gate) { counter++; } });
        Console.WriteLine(counter);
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
        System.Threading.Lock gate = new();
        List<int> values = [];
        Parallel.For(0, 10, i => { lock (gate) { values.Add(i); } });
        Console.WriteLine(values.Count);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock).
