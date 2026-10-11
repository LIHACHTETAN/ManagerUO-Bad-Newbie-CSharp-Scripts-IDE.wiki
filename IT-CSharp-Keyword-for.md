[Українська](CSharp-Keyword-for) · [Русский](RU-CSharp-Keyword-for) · [English](EN-CSharp-Keyword-for) · [Deutsch](DE-CSharp-Keyword-for) · [Français](FR-CSharp-Keyword-for) · [Italiano](IT-CSharp-Keyword-for) · [Español](ES-CSharp-Keyword-for) · [繁體中文](ZH-TW-CSharp-Keyword-for) · [日本語](JA-CSharp-Keyword-for) · [한국어](KO-CSharp-Keyword-for)

# C#: `for`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Un ciclo con un'azione iniziale, una condizione e un'azione dopo ogni iterazione.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Risultato:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
for (int i = 0; i < count; i++) { ... }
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
        for (int i = 0; i < 3; i++) Console.WriteLine(i);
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
        int[] values = [4, 8, 12];
        for (int i = values.Length - 1; i >= 0; i--) Console.WriteLine(values[i]);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-for-statement).
