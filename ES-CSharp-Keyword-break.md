[Українська](CSharp-Keyword-break) · [Русский](RU-CSharp-Keyword-break) · [English](EN-CSharp-Keyword-break) · [Deutsch](DE-CSharp-Keyword-break) · [Français](FR-CSharp-Keyword-break) · [Italiano](IT-CSharp-Keyword-break) · [Español](ES-CSharp-Keyword-break) · [繁體中文](ZH-TW-CSharp-Keyword-break) · [日本語](JA-CSharp-Keyword-break) · [한국어](KO-CSharp-Keyword-break)

# C#: `break`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Termina el bucle o interruptor más cercano. No completa todo el método.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 5; i++)
{
    if (i == 2) break;
    System.Console.WriteLine(i);
}
```

Resultado:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
break;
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
        foreach (int value in new[] { 1, 3, 7, 9 }) { if (value > 5) break; Console.WriteLine(value); }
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
        int state = 2;
        switch (state) { case 1: Console.WriteLine("A"); break; case 2: Console.WriteLine("B"); break; }
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-break-statement).
