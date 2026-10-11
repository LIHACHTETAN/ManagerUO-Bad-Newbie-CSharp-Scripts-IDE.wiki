[Українська](CSharp-Operator-Null-Conditional-Assignment) · [Русский](RU-CSharp-Operator-Null-Conditional-Assignment) · [English](EN-CSharp-Operator-Null-Conditional-Assignment) · [Deutsch](DE-CSharp-Operator-Null-Conditional-Assignment) · [Français](FR-CSharp-Operator-Null-Conditional-Assignment) · [Italiano](IT-CSharp-Operator-Null-Conditional-Assignment) · [Español](ES-CSharp-Operator-Null-Conditional-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Null-Conditional-Assignment) · [日本語](JA-CSharp-Operator-Null-Conditional-Assignment) · [한국어](KO-CSharp-Operator-Null-Conditional-Assignment)

# Assegnazione tramite null-condizionale

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

In C# 14 null l'accesso condizionato può essere la parte sinistra dell'assegnazione. Se il ricevitore è null, la parte destra non viene calcolata.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[]? values = null;
int calls = 0;
int Compute() { calls++; return 7; }
values?[0] = Compute();
System.Console.WriteLine(calls);
```

Risultato:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
receiver?.Property = value; / values?[index] = value;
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
        Profile? profile = new();
        profile?.Name = "Archer";
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get; set; } = ""; }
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
        int[]? values = null;
        int calls = 0;
        int Compute() { calls++; return 7; }
        values?[0] = Compute();
        Console.WriteLine(calls);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-assignment).
