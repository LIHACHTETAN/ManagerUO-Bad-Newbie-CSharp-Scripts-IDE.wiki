[Українська](CSharp-Directive-Warning) · [Русский](RU-CSharp-Directive-Warning) · [English](EN-CSharp-Directive-Warning) · [Deutsch](DE-CSharp-Directive-Warning) · [Français](FR-CSharp-Directive-Warning) · [Italiano](IT-CSharp-Directive-Warning) · [Español](ES-CSharp-Directive-Warning) · [繁體中文](ZH-TW-CSharp-Directive-Warning) · [日本語](JA-CSharp-Directive-Warning) · [한국어](KO-CSharp-Directive-Warning)

# Message du compilateur

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Ajoute un avertissement de droit d'auteur. L'avertissement lui-même n'arrête pas la compilation si les avertissements ne sont pas interprétés comme des erreurs.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#warning Review this example
System.Console.WriteLine("Ready");
```

Résultat:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
#warning message
```

## Exemple 1

```csharp
#warning Review the sample configuration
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
        Console.WriteLine("Ready");
    }
}
```

## Exemple 2

```csharp
#define SAMPLE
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
        #if SAMPLE
        #warning Sample mode is active
        #endif
        Console.WriteLine("Mode selected");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
