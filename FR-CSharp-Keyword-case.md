[Українська](CSharp-Keyword-case) · [Русский](RU-CSharp-Keyword-case) · [English](EN-CSharp-Keyword-case) · [Deutsch](DE-CSharp-Keyword-case) · [Français](FR-CSharp-Keyword-case) · [Italiano](IT-CSharp-Keyword-case) · [Español](ES-CSharp-Keyword-case) · [繁體中文](ZH-TW-CSharp-Keyword-case) · [日本語](JA-CSharp-Keyword-case) · [한국어](KO-CSharp-Keyword-case)

# C#: `case`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Déclare une branche de l'instruction switch ; prend en charge les valeurs, les types, les modèles et les conditions de moment.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int state = 1;
switch (state)
{
    case 1: System.Console.WriteLine("Ready"); break;
    default: System.Console.WriteLine("Unknown"); break;
}
```

Résultat:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        object value = 12;
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-switch-statement).
