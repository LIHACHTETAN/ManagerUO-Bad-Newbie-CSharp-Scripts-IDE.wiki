[Українська](CSharp-Keyword-if) · [Русский](RU-CSharp-Keyword-if) · [English](EN-CSharp-Keyword-if) · [Deutsch](DE-CSharp-Keyword-if) · [Français](FR-CSharp-Keyword-if) · [Italiano](IT-CSharp-Keyword-if) · [Español](ES-CSharp-Keyword-if) · [繁體中文](ZH-TW-CSharp-Keyword-if) · [日本語](JA-CSharp-Keyword-if) · [한국어](KO-CSharp-Keyword-if)

# C#: `if`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Exécute le bloc lorsque l'expression logique est égale à true.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
if (health < 50) System.Console.WriteLine("Low");
```

Résultat:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
if (condition) { ... }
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
        int health = 35;
        if (health < 50) Console.WriteLine("Heal");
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
        string? name = "Archer";
        if (name is { Length: > 0 }) Console.WriteLine(name.ToUpperInvariant());
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
