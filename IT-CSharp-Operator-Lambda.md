[Українська](CSharp-Operator-Lambda) · [Русский](RU-CSharp-Operator-Lambda) · [English](EN-CSharp-Operator-Lambda) · [Deutsch](DE-CSharp-Operator-Lambda) · [Français](FR-CSharp-Operator-Lambda) · [Italiano](IT-CSharp-Operator-Lambda) · [Español](ES-CSharp-Operator-Lambda) · [繁體中文](ZH-TW-CSharp-Operator-Lambda) · [日本語](JA-CSharp-Operator-Lambda) · [한국어](KO-CSharp-Operator-Lambda)

# Espressioni lambda ed espressioni del corpo

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Dichiara una funzione anonima o un membro con corpo di espressione concisa. I parametri e il tipo di risultato vengono dedotti dal contesto quando possibile.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Risultato:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
value => expression / (left, right) => { ... }
```

## Esempio 1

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
        Func<int, int> square = value => value * value;
        Console.WriteLine(square(4));
    }
}
```

## Esempio 2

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
        int offset = 3;
        Func<int, int> adjusted = value => { int result = value + offset; return result; };
        Console.WriteLine(adjusted(5));
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).
