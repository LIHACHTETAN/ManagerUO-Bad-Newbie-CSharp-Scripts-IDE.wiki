[Українська](CSharp-Keyword-await) · [Русский](RU-CSharp-Keyword-await) · [English](EN-CSharp-Keyword-await) · [Deutsch](DE-CSharp-Keyword-await) · [Français](FR-CSharp-Keyword-await) · [Italiano](IT-CSharp-Keyword-await) · [Español](ES-CSharp-Keyword-await) · [繁體中文](ZH-TW-CSharp-Keyword-await) · [日本語](JA-CSharp-Keyword-await) · [한국어](KO-CSharp-Keyword-await)

# C#: `await`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Attend de manière asynchrone une opération attendue et reçoit son résultat ; des erreurs de fonctionnement apparaissent lors de l'attente.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("Done");
```

Résultat:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
var result = await operation;
```

## Exemple 1 : formulaire de base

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
        int result = await Jobs.DoubleAsync(4);
        Console.WriteLine(result);
    }
}
public static class Jobs { public static async Task<int> DoubleAsync(int value) { await Task.Delay(1); return value * 2; } }
```

## Exemple 2 : une autre forme pratique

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
        Task<int>[] jobs = [Jobs.CountAsync(2), Jobs.CountAsync(3)];
        int[] results = await Task.WhenAll(jobs);
        Console.WriteLine(results.Sum());
    }
}
public static class Jobs { public static async Task<int> CountAsync(int value) { await Task.Yield(); return value; } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await).
