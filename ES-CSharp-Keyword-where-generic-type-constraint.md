[Українська](CSharp-Keyword-where-generic-type-constraint) · [Русский](RU-CSharp-Keyword-where-generic-type-constraint) · [English](EN-CSharp-Keyword-where-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-where-generic-type-constraint) · [Français](FR-CSharp-Keyword-where-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-where-generic-type-constraint) · [Español](ES-CSharp-Keyword-where-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-where-generic-type-constraint) · [日本語](JA-CSharp-Keyword-where-generic-type-constraint) · [한국어](KO-CSharp-Keyword-where-generic-type-constraint)

# C#: `where` — límite de parámetro de tipo

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Especifica los requisitos de los parámetros de tipo: clase base, interfaz, clase/estructura, new(), notnull, no administrado y otras combinaciones permitidas.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Create<T>() where T : new() => new T();
System.Console.WriteLine(Create<Item>().Name);
class Item { public string Name => "Ore"; }
```

Resultado:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
where T : constraint1, constraint2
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
        Counter counter = Factory.Create<Counter>();
        Console.WriteLine(counter.Value);
    }
}
public class Counter { public int Value => 7; }
public static class Factory { public static T Create<T>() where T : class, new() => new T(); }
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
        Console.WriteLine(Values.Sum<Number>());
    }
}
public interface IValue { int Value { get; } }
public readonly struct Number : IValue { public int Value => 5; }
public static class Values { public static int Sum<T>() where T : struct, IValue { T value = new(); return value.Value; } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
