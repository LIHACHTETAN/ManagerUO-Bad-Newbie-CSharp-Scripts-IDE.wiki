[Українська](CSharp-Keyword-void) · [Русский](RU-CSharp-Keyword-void) · [English](EN-CSharp-Keyword-void) · [Deutsch](DE-CSharp-Keyword-void) · [Français](FR-CSharp-Keyword-void) · [Italiano](IT-CSharp-Keyword-void) · [Español](ES-CSharp-Keyword-void) · [繁體中文](ZH-TW-CSharp-Keyword-void) · [日本語](JA-CSharp-Keyword-void) · [한국어](KO-CSharp-Keyword-void)

# C#: `void`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

La méthode ne renvoie pas de valeur. Un appel est utilisé comme une déclaration ; return termine la méthode sans résultat.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Report() { System.Console.WriteLine("Ready"); }
Report();
```

Résultat:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
static void Report(string text) { ... }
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
        Reports.Show("Ready");
    }
}
public static class Reports { public static void Show(string text) { Console.WriteLine(text); } }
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
        Action<string> writer = Reports.Show;
        writer("Finished");
    }
}
public static class Reports { public static void Show(string text) { if (text.Length == 0) return; Console.WriteLine(text); } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/void).
