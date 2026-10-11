[Українська](CSharp-Keyword-out) · [Русский](RU-CSharp-Keyword-out) · [English](EN-CSharp-Keyword-out) · [Deutsch](DE-CSharp-Keyword-out) · [Français](FR-CSharp-Keyword-out) · [Italiano](IT-CSharp-Keyword-out) · [Español](ES-CSharp-Keyword-out) · [繁體中文](ZH-TW-CSharp-Keyword-out) · [日本語](JA-CSharp-Keyword-out) · [한국어](KO-CSharp-Keyword-out)

# C#: `out`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Consente al metodo di scrivere il risultato nel parametro; il metodo deve assegnarlo prima di tornare normalmente. Nel tipo generico, imposta la covarianza.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int number))
    System.Console.WriteLine(number);
```

Risultato:

```text
12
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
Method(out value) / interface IProducer<out T>
```

## Esempio 1: forma base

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

## Esempio 2: un'altra forma pratica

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out).
