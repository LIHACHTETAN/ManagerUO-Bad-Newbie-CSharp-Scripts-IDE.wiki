[Українська](CSharp-Operator-Conditional) · [Русский](RU-CSharp-Operator-Conditional) · [English](EN-CSharp-Operator-Conditional) · [Deutsch](DE-CSharp-Operator-Conditional) · [Français](FR-CSharp-Operator-Conditional) · [Italiano](IT-CSharp-Operator-Conditional) · [Español](ES-CSharp-Operator-Conditional) · [繁體中文](ZH-TW-CSharp-Operator-Conditional) · [日本語](JA-CSharp-Operator-Conditional) · [한국어](KO-CSharp-Operator-Conditional)

# Expresión condicional

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Calcula solo una de las dos ramas bajo la condición bool y devuelve su resultado. También admite referencia condicional.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
string label = health < 50 ? "Low" : "Ready";
System.Console.WriteLine(label);
```

Resultado:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
condition ? whenTrue : whenFalse
```

## Ejemplo 1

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
        int health = 35;
        string action = health < 50 ? "Heal" : "Ready";
        Console.WriteLine(action);
    }
}
```

## Ejemplo 2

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
        int left = 2, right = 5;
        ref int selected = ref (left > right ? ref left : ref right);
        selected++;
        Console.WriteLine($"{left}:{right}");
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator).
