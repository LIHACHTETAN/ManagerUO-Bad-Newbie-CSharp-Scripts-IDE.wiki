[Українська](CSharp-Keyword-stackalloc) · [Русский](RU-CSharp-Keyword-stackalloc) · [English](EN-CSharp-Keyword-stackalloc) · [Deutsch](DE-CSharp-Keyword-stackalloc) · [Français](FR-CSharp-Keyword-stackalloc) · [Italiano](IT-CSharp-Keyword-stackalloc) · [Español](ES-CSharp-Keyword-stackalloc) · [繁體中文](ZH-TW-CSharp-Keyword-stackalloc) · [日本語](JA-CSharp-Keyword-stackalloc) · [한국어](KO-CSharp-Keyword-stackalloc)

# C#: `stackalloc`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Asigna un búfer en la pila de la llamada actual; permite la forma de puntero o tramo. El tamaño del buffer debe ser limitado.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Resultado:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
Span<int> values = stackalloc int[3];
```

En .csproj, establezca <AllowUnsafeBlocks>true</AllowUnsafeBlocks>. Para los datos administrados, normalmente es más fácil trabajar con Span<T> sin punteros sin formato.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        Span<int> values = stackalloc int[3];
        values[0] = 2; values[1] = 4; values[2] = 8;
        int sum = 0; foreach (int value in values) sum += value;
        Console.WriteLine(sum);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/stackalloc).
