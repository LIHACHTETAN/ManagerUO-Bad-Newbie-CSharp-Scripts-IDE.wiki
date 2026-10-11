[Українська](CSharp-Keyword-yield) · [Русский](RU-CSharp-Keyword-yield) · [English](EN-CSharp-Keyword-yield) · [Deutsch](DE-CSharp-Keyword-yield) · [Français](FR-CSharp-Keyword-yield) · [Italiano](IT-CSharp-Keyword-yield) · [Español](ES-CSharp-Keyword-yield) · [繁體中文](ZH-TW-CSharp-Keyword-yield) · [日本語](JA-CSharp-Keyword-yield) · [한국어](KO-CSharp-Keyword-yield)

# C#: `yield`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Crea un método iterador: el rendimiento de retorno emite el siguiente elemento; la ruptura de rendimiento finaliza la secuencia. El código se ejecuta mientras se itera.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Collections.Generic.IEnumerable<int> Numbers()
{
    yield return 1;
    yield return 2;
}
foreach (int value in Numbers()) System.Console.WriteLine(value);
```

Resultado:

```text
1
2
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
yield return expression; / yield break;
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
        foreach (int value in Sequences.Count(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static IEnumerable<int> Count(int count) { for (int i = 0; i < count; i++) yield return i; yield break; } }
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
        await foreach (int value in Sequences.CountAsync(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static async IAsyncEnumerable<int> CountAsync(int count) { for (int i = 0; i < count; i++) { await Task.Delay(1); yield return i; } } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/yield).
