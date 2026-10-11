[Українська](CSharp-Keyword-while) · [Русский](RU-CSharp-Keyword-while) · [English](EN-CSharp-Keyword-while) · [Deutsch](DE-CSharp-Keyword-while) · [Français](FR-CSharp-Keyword-while) · [Italiano](IT-CSharp-Keyword-while) · [Español](ES-CSharp-Keyword-while) · [繁體中文](ZH-TW-CSharp-Keyword-while) · [日本語](JA-CSharp-Keyword-while) · [한국어](KO-CSharp-Keyword-while)

# C#: `while`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Comprueba la condición antes de cada iteración, por lo que es posible que el cuerpo no se ejecute una vez.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 0;
while (count < 2) System.Console.WriteLine(count++);
```

Resultado:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
while (condition) { ... }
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
        while (count < 3) { Console.WriteLine(count); count++; }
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
        Queue<string> queue = new(["A", "B"]);
        while (queue.TryDequeue(out string? value)) Console.WriteLine(value);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-while-statement).
