[Українська](CSharp-Keyword-params) · [Русский](RU-CSharp-Keyword-params) · [English](EN-CSharp-Keyword-params) · [Deutsch](DE-CSharp-Keyword-params) · [Français](FR-CSharp-Keyword-params) · [Italiano](IT-CSharp-Keyword-params) · [Español](ES-CSharp-Keyword-params) · [繁體中文](ZH-TW-CSharp-Keyword-params) · [日本語](JA-CSharp-Keyword-params) · [한국어](KO-CSharp-Keyword-params)

# C#: `params`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Consente chiamate con un numero diverso di argomenti; passa un array o un modulo di raccolta supportato. È l'ultimo parametro del metodo.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Sum(params int[] values)
{
    int total = 0;
    foreach (int value in values) total += value;
    return total;
}
System.Console.WriteLine(Sum(1, 2, 3));
```

Risultato:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
Method(params int[] values) / Method(params ReadOnlySpan<int> values)
```

le raccolte params sono disponibili da C# 13. La forma massiccia esiste nelle versioni precedenti della lingua.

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
        Console.WriteLine(Numbers.Sum(1, 2, 3));
        Console.WriteLine(Numbers.Sum(new int[] { 4, 5 }));
    }
}
public static class Numbers { public static int Sum(params int[] values) => values.Sum(); }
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
        Console.WriteLine(Numbers.Sum(2, 4, 6));
    }
}
public static class Numbers { public static int Sum(params ReadOnlySpan<int> values) { int sum = 0; foreach (int value in values) sum += value; return sum; } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/method-parameters#params-modifier).
