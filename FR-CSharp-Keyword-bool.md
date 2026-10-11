[Українська](CSharp-Keyword-bool) · [Русский](RU-CSharp-Keyword-bool) · [English](EN-CSharp-Keyword-bool) · [Deutsch](DE-CSharp-Keyword-bool) · [Français](FR-CSharp-Keyword-bool) · [Italiano](IT-CSharp-Keyword-bool) · [Español](ES-CSharp-Keyword-bool) · [繁體中文](ZH-TW-CSharp-Keyword-bool) · [日本語](JA-CSharp-Keyword-bool) · [한국어](KO-CSharp-Keyword-bool)

# C#: `bool`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Type booléen avec deux valeurs : true et false.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

Résultat:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
bool ready = true; bool stopped = false;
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
        bool ready = true; bool stopped = false;
        Console.WriteLine(ready && !stopped);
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
        bool[] flags = [true, false, true];
        int enabled = flags.Count(value => value == true);
        Console.WriteLine(enabled);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool).
