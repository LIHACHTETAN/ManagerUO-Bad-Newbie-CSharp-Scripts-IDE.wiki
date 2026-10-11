[Українська](CSharp-Keyword-params) · [Русский](RU-CSharp-Keyword-params) · [English](EN-CSharp-Keyword-params) · [Deutsch](DE-CSharp-Keyword-params) · [Français](FR-CSharp-Keyword-params) · [Italiano](IT-CSharp-Keyword-params) · [Español](ES-CSharp-Keyword-params) · [繁體中文](ZH-TW-CSharp-Keyword-params) · [日本語](JA-CSharp-Keyword-params) · [한국어](KO-CSharp-Keyword-params)

# C#: `params`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Permite llamar con diferente número de argumentos; pasa una matriz o un formulario de colección compatible. Es el último parámetro del método.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Sum(params int[] values)
{
    int total = 0;
    foreach (int value in values) total += value;
    return total;
}
System.Console.WriteLine(Sum(1, 2, 3));
```

Resultado:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
Method(params int[] values) / Method(params ReadOnlySpan<int> values)
```

Las colecciones de parámetros están disponibles en C# 13. La forma masiva existe en versiones anteriores del idioma.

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
        Console.WriteLine(Numbers.Sum(1, 2, 3));
        Console.WriteLine(Numbers.Sum(new int[] { 4, 5 }));
    }
}
public static class Numbers { public static int Sum(params int[] values) => values.Sum(); }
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
        Console.WriteLine(Numbers.Sum(2, 4, 6));
    }
}
public static class Numbers { public static int Sum(params ReadOnlySpan<int> values) { int sum = 0; foreach (int value in values) sum += value; return sum; } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters#params-modifier).
