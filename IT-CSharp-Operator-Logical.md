[Українська](CSharp-Operator-Logical) · [Русский](RU-CSharp-Operator-Logical) · [English](EN-CSharp-Operator-Logical) · [Deutsch](DE-CSharp-Operator-Logical) · [Français](FR-CSharp-Operator-Logical) · [Italiano](IT-CSharp-Operator-Logical) · [Español](ES-CSharp-Operator-Logical) · [繁體中文](ZH-TW-CSharp-Operator-Logical) · [日本語](JA-CSharp-Operator-Logical) · [한국어](KO-CSharp-Operator-Logical)

# Operazioni logiche

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

&& e || può mancare la parte giusta; & e | calcolarli entrambi. ! nega, ^ controlla la differenza dei valori logici.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

Risultato:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
!condition / left && right / left || right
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
        bool ready = true, blocked = false;
        Console.WriteLine($"{!blocked}:{ready && !blocked}:{ready || blocked}:{ready ^ blocked}");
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
        int calls = 0;
        bool Check() { calls++; return true; }
        bool shortResult = false && Check();
        bool fullResult = false & Check();
        Console.WriteLine($"{shortResult}:{fullResult}:{calls}");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators).
