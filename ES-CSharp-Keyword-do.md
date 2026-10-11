[Українська](CSharp-Keyword-do) · [Русский](RU-CSharp-Keyword-do) · [English](EN-CSharp-Keyword-do) · [Deutsch](DE-CSharp-Keyword-do) · [Français](FR-CSharp-Keyword-do) · [Italiano](IT-CSharp-Keyword-do) · [Español](ES-CSharp-Keyword-do) · [繁體中文](ZH-TW-CSharp-Keyword-do) · [日本語](JA-CSharp-Keyword-do) · [한국어](KO-CSharp-Keyword-do)

# C#: `do`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Ejecuta el cuerpo del bucle antes de comprobar la condición, es decir, al menos una vez.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 5;
do { System.Console.WriteLine(count); } while (count < 0);
```

Resultado:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
do { ... } while (condition);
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
        int count = 0;
        do { Console.WriteLine(count++); } while (count < 3);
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
        int value = 20;
        do { value /= 2; Console.WriteLine(value); } while (value > 3);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-do-statement).
