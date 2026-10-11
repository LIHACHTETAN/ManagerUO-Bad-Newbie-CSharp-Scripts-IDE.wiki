[Українська](CSharp-Keyword-for) · [Русский](RU-CSharp-Keyword-for) · [English](EN-CSharp-Keyword-for) · [Deutsch](DE-CSharp-Keyword-for) · [Français](FR-CSharp-Keyword-for) · [Italiano](IT-CSharp-Keyword-for) · [Español](ES-CSharp-Keyword-for) · [繁體中文](ZH-TW-CSharp-Keyword-for) · [日本語](JA-CSharp-Keyword-for) · [한국어](KO-CSharp-Keyword-for)

# C#: `for`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Une boucle avec une action initiale, une condition et une action après chaque itération.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Résultat:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
for (int i = 0; i < count; i++) { ... }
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
        for (int i = 0; i < 3; i++) Console.WriteLine(i);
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
        int[] values = [4, 8, 12];
        for (int i = values.Length - 1; i >= 0; i--) Console.WriteLine(values[i]);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-for-statement).
