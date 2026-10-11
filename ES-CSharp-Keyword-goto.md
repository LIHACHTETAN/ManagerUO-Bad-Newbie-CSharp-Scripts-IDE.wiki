[Українська](CSharp-Keyword-goto) · [Русский](RU-CSharp-Keyword-goto) · [English](EN-CSharp-Keyword-goto) · [Deutsch](DE-CSharp-Keyword-goto) · [Français](FR-CSharp-Keyword-goto) · [Italiano](IT-CSharp-Keyword-goto) · [Español](ES-CSharp-Keyword-goto) · [繁體中文](ZH-TW-CSharp-Keyword-goto) · [日本語](JA-CSharp-Keyword-goto) · [한국어](KO-CSharp-Keyword-goto)

# C#: `goto`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Salta a la etiqueta, caso o valor predeterminado en el área disponible. Úselo con cuidado: las transiciones arbitrarias dificultan la lectura.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
goto finished;
finished:
System.Console.WriteLine("Done");
```

Resultado:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
goto label; / goto case value; / goto default;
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
        int attempt = 0;
        retry:
        attempt++;
        Console.WriteLine(attempt);
        if (attempt < 3) goto retry;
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
        int state = 1;
        switch (state) { case 1: Console.WriteLine("Prepare"); goto case 2; case 2: Console.WriteLine("Execute"); break; default: Console.WriteLine("Stop"); break; }
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement).
