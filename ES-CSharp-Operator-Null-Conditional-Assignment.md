[Українська](CSharp-Operator-Null-Conditional-Assignment) · [Русский](RU-CSharp-Operator-Null-Conditional-Assignment) · [English](EN-CSharp-Operator-Null-Conditional-Assignment) · [Deutsch](DE-CSharp-Operator-Null-Conditional-Assignment) · [Français](FR-CSharp-Operator-Null-Conditional-Assignment) · [Italiano](IT-CSharp-Operator-Null-Conditional-Assignment) · [Español](ES-CSharp-Operator-Null-Conditional-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Null-Conditional-Assignment) · [日本語](JA-CSharp-Operator-Null-Conditional-Assignment) · [한국어](KO-CSharp-Operator-Null-Conditional-Assignment)

# Asignación mediante null-condicional

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

En C# 14 null, el acceso condicional puede ser la parte izquierda de la tarea. Si el receptor es null, no se calcula la parte derecha.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[]? values = null;
int calls = 0;
int Compute() { calls++; return 7; }
values?[0] = Compute();
System.Console.WriteLine(calls);
```

Resultado:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
receiver?.Property = value; / values?[index] = value;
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
        Profile? profile = new();
        profile?.Name = "Archer";
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get; set; } = ""; }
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
        int[]? values = null;
        int calls = 0;
        int Compute() { calls++; return 7; }
        values?[0] = Compute();
        Console.WriteLine(calls);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-assignment).
