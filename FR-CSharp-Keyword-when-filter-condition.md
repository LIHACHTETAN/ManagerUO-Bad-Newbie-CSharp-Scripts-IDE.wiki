[Українська](CSharp-Keyword-when-filter-condition) · [Русский](RU-CSharp-Keyword-when-filter-condition) · [English](EN-CSharp-Keyword-when-filter-condition) · [Deutsch](DE-CSharp-Keyword-when-filter-condition) · [Français](FR-CSharp-Keyword-when-filter-condition) · [Italiano](IT-CSharp-Keyword-when-filter-condition) · [Español](ES-CSharp-Keyword-when-filter-condition) · [繁體中文](ZH-TW-CSharp-Keyword-when-filter-condition) · [日本語](JA-CSharp-Keyword-when-filter-condition) · [한국어](KO-CSharp-Keyword-when-filter-condition)

# C# : `when` est la condition du filtre

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Filtre une exception catch ou ajoute une condition à la branche de correspondance de modèle.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.Exception("sample"); }
catch (System.Exception error) when (error.Message == "sample")
{
    System.Console.WriteLine("Matched");
}
```

Résultat:

```text
Matched
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
catch (Exception e) when (condition) / case pattern when condition:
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
        try { throw new ArgumentException("sample", "count"); }
        catch (ArgumentException error) when (error.ParamName == "count") { Console.WriteLine("Handled count"); }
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
        object value = 20;
        switch (value) { case int number when number > 10: Console.WriteLine("Large"); break; case int: Console.WriteLine("Small"); break; }
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when).
