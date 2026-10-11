[Українська](CSharp-Keyword-while) · [Русский](RU-CSharp-Keyword-while) · [English](EN-CSharp-Keyword-while) · [Deutsch](DE-CSharp-Keyword-while) · [Français](FR-CSharp-Keyword-while) · [Italiano](IT-CSharp-Keyword-while) · [Español](ES-CSharp-Keyword-while) · [繁體中文](ZH-TW-CSharp-Keyword-while) · [日本語](JA-CSharp-Keyword-while) · [한국어](KO-CSharp-Keyword-while)

# C#: `while`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Controlla la condizione prima di ogni iterazione, quindi il corpo potrebbe non essere eseguito una volta.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 0;
while (count < 2) System.Console.WriteLine(count++);
```

Risultato:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
while (condition) { ... }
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
        int count = 0;
        while (count < 3) { Console.WriteLine(count); count++; }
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
        Queue<string> queue = new(["A", "B"]);
        while (queue.TryDequeue(out string? value)) Console.WriteLine(value);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-while-statement).
