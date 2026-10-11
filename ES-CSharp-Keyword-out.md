[Українська](CSharp-Keyword-out) · [Русский](RU-CSharp-Keyword-out) · [English](EN-CSharp-Keyword-out) · [Deutsch](DE-CSharp-Keyword-out) · [Français](FR-CSharp-Keyword-out) · [Italiano](IT-CSharp-Keyword-out) · [Español](ES-CSharp-Keyword-out) · [繁體中文](ZH-TW-CSharp-Keyword-out) · [日本語](JA-CSharp-Keyword-out) · [한국어](KO-CSharp-Keyword-out)

# C#: `out`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Permite que el método escriba el resultado en el parámetro; el método debe asignarlo antes de regresar normalmente. En el tipo genérico, establece la covarianza.

## Sintaxis

```csharp
Method(out value) / interface IProducer<out T>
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
        if (int.TryParse("42", out int number)) Console.WriteLine(number);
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
        IProducer<string> text = new TextProducer();
        IProducer<object> value = text;
        Console.WriteLine(value.Create());
    }
}
public interface IProducer<out T> { T Create(); }
public class TextProducer : IProducer<string> { public string Create() => "ore"; }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out).
