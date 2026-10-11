[Українська](CSharp-Keyword-else) · [Русский](RU-CSharp-Keyword-else) · [English](EN-CSharp-Keyword-else) · [Deutsch](DE-CSharp-Keyword-else) · [Français](FR-CSharp-Keyword-else) · [Italiano](IT-CSharp-Keyword-else) · [Español](ES-CSharp-Keyword-else) · [繁體中文](ZH-TW-CSharp-Keyword-else) · [日本語](JA-CSharp-Keyword-else) · [한국어](KO-CSharp-Keyword-else)

# C#: `else`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Imposta il ramo per il risultato falso del precedente if; altrimenti se aggiunge il seguente controllo.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

Risultato:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
if (condition) { ... } else { ... }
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
        int health = 80;
        if (health < 50) Console.WriteLine("Heal"); else Console.WriteLine("Ready");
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
        int level = 2;
        if (level == 0) Console.WriteLine("None");
        else if (level == 1) Console.WriteLine("Low");
        else Console.WriteLine("High");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
