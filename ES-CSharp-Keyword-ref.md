[Українська](CSharp-Keyword-ref) · [Русский](RU-CSharp-Keyword-ref) · [English](EN-CSharp-Keyword-ref) · [Deutsch](DE-CSharp-Keyword-ref) · [Français](FR-CSharp-Keyword-ref) · [Italiano](IT-CSharp-Keyword-ref) · [Español](ES-CSharp-Keyword-ref) · [繁體中文](ZH-TW-CSharp-Keyword-ref) · [日本語](JA-CSharp-Keyword-ref) · [한국어](KO-CSharp-Keyword-ref)

# C#: `ref`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Pasa o devuelve una referencia a una variable; Declara referencia local, campo de referencia y estructura de referencia. Las reglas de por vida no le permiten devolver una referencia a una variable local.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Add(ref int value) { value += 2; }
int count = 3;
Add(ref count);
System.Console.WriteLine(count);
```

Resultado:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
Method(ref value) / ref int alias = ref value / ref struct Type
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
        int number = 3;
        Values.Increment(ref number);
        Console.WriteLine(number);
    }
}
public static class Values { public static void Increment(ref int value) { value++; } }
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
        int[] values = [2, 4];
        ref int first = ref Arrays.First(values);
        first = 9;
        Console.WriteLine(values[0]);
    }
}
public static class Arrays { public static ref int First(int[] values) => ref values[0]; }
```

## Ejemplo 3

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
        int left = 2, right = 4;
        ref int selected = ref (left > right ? ref left : ref right);
        selected += 10;
        Console.WriteLine($"{left}:{right}");
    }
}
```

## Ejemplo 4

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
        int number = 3;
        Reference holder = new(ref number);
        holder.Value = 9;
        Console.WriteLine(number);
    }
}
public ref struct Reference { public ref int Value; public Reference(ref int value) { Value = ref value; } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/ref).
