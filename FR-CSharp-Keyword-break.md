[Українська](CSharp-Keyword-break) · [Русский](RU-CSharp-Keyword-break) · [English](EN-CSharp-Keyword-break) · [Deutsch](DE-CSharp-Keyword-break) · [Français](FR-CSharp-Keyword-break) · [Italiano](IT-CSharp-Keyword-break) · [Español](ES-CSharp-Keyword-break) · [繁體中文](ZH-TW-CSharp-Keyword-break) · [日本語](JA-CSharp-Keyword-break) · [한국어](KO-CSharp-Keyword-break)

# C#: `break`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Termine la boucle ou le commutateur le plus proche. Ne complète pas toute la méthode.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 5; i++)
{
    if (i == 2) break;
    System.Console.WriteLine(i);
}
```

Résultat:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
break;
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
        foreach (int value in new[] { 1, 3, 7, 9 }) { if (value > 5) break; Console.WriteLine(value); }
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
        int state = 2;
        switch (state) { case 1: Console.WriteLine("A"); break; case 2: Console.WriteLine("B"); break; }
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-break-statement).
