[Українська](CSharp-Operator-Equality) · [Русский](RU-CSharp-Operator-Equality) · [English](EN-CSharp-Operator-Equality) · [Deutsch](DE-CSharp-Operator-Equality) · [Français](FR-CSharp-Operator-Equality) · [Italiano](IT-CSharp-Operator-Equality) · [Español](ES-CSharp-Operator-Equality) · [繁體中文](ZH-TW-CSharp-Operator-Equality) · [日本語](JA-CSharp-Operator-Equality) · [한국어](KO-CSharp-Operator-Equality)

# Uguaglianza

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Verifica l'uguaglianza o la disuguaglianza. Per le classi, il confronto normale spesso controlla i riferimenti; string e il record hanno un comportamento in base al valore.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string first = "ore";
string second = new string(['o', 'r', 'e']);
System.Console.WriteLine(first == second);
```

Risultato:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
left == right / left != right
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
        string left = "ore", right = new string(['o', 'r', 'e']);
        Console.WriteLine(left == right);
        Console.WriteLine(left != "wood");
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
        Point first = new(1, 2), second = new(1, 2);
        Console.WriteLine(first == second);
    }
}
public readonly record struct Point(int X, int Y);
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators).
