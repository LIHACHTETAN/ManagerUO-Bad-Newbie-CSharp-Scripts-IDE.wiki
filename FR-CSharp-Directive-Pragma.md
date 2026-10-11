[Українська](CSharp-Directive-Pragma) · [Русский](RU-CSharp-Directive-Pragma) · [English](EN-CSharp-Directive-Pragma) · [Deutsch](DE-CSharp-Directive-Pragma) · [Français](FR-CSharp-Directive-Pragma) · [Italiano](IT-CSharp-Directive-Pragma) · [Español](ES-CSharp-Directive-Pragma) · [繁體中文](ZH-TW-CSharp-Directive-Pragma) · [日本語](JA-CSharp-Directive-Pragma) · [한국어](KO-CSharp-Directive-Pragma)

# Gestion des diagnostics

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

la désactivation/la restauration des avertissements modifie les avertissements sélectionnés. checksum spécifie la somme de contrôle pour les informations de débogage de la source générée.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#pragma warning disable CS0168
int unused;
#pragma warning restore CS0168
System.Console.WriteLine("Ready");
```

Résultat:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
#pragma warning disable CODE / restore CODE
```

## Exemple 1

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
        #pragma warning disable CS0168
        int unused;
        #pragma warning restore CS0168
        Console.WriteLine("Ready");
    }
}
```

## Exemple 2

```csharp
#pragma checksum "Generated.cs" "{8829d00f-11b8-4213-878b-770e8597ac16}" "00112233445566778899AABBCCDDEEFF"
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
        Console.WriteLine("Source mapped");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
