[Українська](CSharp-Keyword-string) · [Русский](RU-CSharp-Keyword-string) · [English](EN-CSharp-Keyword-string) · [Deutsch](DE-CSharp-Keyword-string) · [Français](FR-CSharp-Keyword-string) · [Italiano](IT-CSharp-Keyword-string) · [Español](ES-CSharp-Keyword-string) · [繁體中文](ZH-TW-CSharp-Keyword-string) · [日本語](JA-CSharp-Keyword-string) · [한국어](KO-CSharp-Keyword-string)

# C#: `string`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Séquence invariable d'éléments de code UTF-16. Les opérations sur les chaînes renvoient de nouvelles chaînes.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "Player";
System.Console.WriteLine($"Hello, {name}!");
```

Résultat:

```text
Hello, Player!
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
string message = "Ready";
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
        string name = "Player";
        string message = $"Hello, {name}!";
        Console.WriteLine(message);
    }
}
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
        string text = " ore, wood, food ";
        string[] parts = text.Split(',', StringSplitOptions.TrimEntries);
        Console.WriteLine(string.Join(" | ", parts));
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
