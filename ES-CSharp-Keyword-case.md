[Українська](CSharp-Keyword-case) · [Русский](RU-CSharp-Keyword-case) · [English](EN-CSharp-Keyword-case) · [Deutsch](DE-CSharp-Keyword-case) · [Français](FR-CSharp-Keyword-case) · [Italiano](IT-CSharp-Keyword-case) · [Español](ES-CSharp-Keyword-case) · [繁體中文](ZH-TW-CSharp-Keyword-case) · [日本語](JA-CSharp-Keyword-case) · [한국어](KO-CSharp-Keyword-case)

# C#: `case`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Declara una rama de la declaración de cambio; admite valores, tipos, patrones y condiciones de cuándo.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int state = 1;
switch (state)
{
    case 1: System.Console.WriteLine("Ready"); break;
    default: System.Console.WriteLine("Unknown"); break;
}
```

Resultado:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        object value = 12;
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-switch-statement).
