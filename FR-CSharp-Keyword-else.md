[Українська](CSharp-Keyword-else) · [Русский](RU-CSharp-Keyword-else) · [English](EN-CSharp-Keyword-else) · [Deutsch](DE-CSharp-Keyword-else) · [Français](FR-CSharp-Keyword-else) · [Italiano](IT-CSharp-Keyword-else) · [Español](ES-CSharp-Keyword-else) · [繁體中文](ZH-TW-CSharp-Keyword-else) · [日本語](JA-CSharp-Keyword-else) · [한국어](KO-CSharp-Keyword-else)

# C#: `else`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Définit la branche pour le résultat faux du if précédent ; else if ajoute la vérification suivante.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

Résultat:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
if (condition) { ... } else { ... }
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
        int health = 80;
        if (health < 50) Console.WriteLine("Heal"); else Console.WriteLine("Ready");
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
        int level = 2;
        if (level == 0) Console.WriteLine("None");
        else if (level == 1) Console.WriteLine("Low");
        else Console.WriteLine("High");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
