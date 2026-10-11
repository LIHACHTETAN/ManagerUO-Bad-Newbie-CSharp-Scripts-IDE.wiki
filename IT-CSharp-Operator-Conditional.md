[Українська](CSharp-Operator-Conditional) · [Русский](RU-CSharp-Operator-Conditional) · [English](EN-CSharp-Operator-Conditional) · [Deutsch](DE-CSharp-Operator-Conditional) · [Français](FR-CSharp-Operator-Conditional) · [Italiano](IT-CSharp-Operator-Conditional) · [Español](ES-CSharp-Operator-Conditional) · [繁體中文](ZH-TW-CSharp-Operator-Conditional) · [日本語](JA-CSharp-Operator-Conditional) · [한국어](KO-CSharp-Operator-Conditional)

# Espressione condizionale

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Calcola solo uno dei due rami sotto la condizione bool e restituisce il risultato. Supporta anche il rif condizionale.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
string label = health < 50 ? "Low" : "Ready";
System.Console.WriteLine(label);
```

Risultato:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
condition ? whenTrue : whenFalse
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
        int health = 35;
        string action = health < 50 ? "Heal" : "Ready";
        Console.WriteLine(action);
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
        int left = 2, right = 5;
        ref int selected = ref (left > right ? ref left : ref right);
        selected++;
        Console.WriteLine($"{left}:{right}");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator).
