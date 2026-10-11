[Українська](CSharp-Keyword-global) · [Русский](RU-CSharp-Keyword-global) · [English](EN-CSharp-Keyword-global) · [Deutsch](DE-CSharp-Keyword-global) · [Français](FR-CSharp-Keyword-global) · [Italiano](IT-CSharp-Keyword-global) · [Español](ES-CSharp-Keyword-global) · [繁體中文](ZH-TW-CSharp-Keyword-global) · [日本語](JA-CSharp-Keyword-global) · [한국어](KO-CSharp-Keyword-global)

# C#: `global`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Le qualificatif global:: démarre la recherche à partir de l'espace de noms racine ; global using importe les noms dans tous les fichiers du projet.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Root namespace");
```

Résultat:

```text
Root namespace
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
global::System.Console / global using Namespace;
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
        global::System.Console.WriteLine("Root namespace");
    }
}
```

## Exemple 2 : une autre forme pratique

```csharp
global using System;
public static class Program { public static void Main() { Console.WriteLine("Shared import"); } }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier).
