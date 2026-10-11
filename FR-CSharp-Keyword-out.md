[Українська](CSharp-Keyword-out) · [Русский](RU-CSharp-Keyword-out) · [English](EN-CSharp-Keyword-out) · [Deutsch](DE-CSharp-Keyword-out) · [Français](FR-CSharp-Keyword-out) · [Italiano](IT-CSharp-Keyword-out) · [Español](ES-CSharp-Keyword-out) · [繁體中文](ZH-TW-CSharp-Keyword-out) · [日本語](JA-CSharp-Keyword-out) · [한국어](KO-CSharp-Keyword-out)

# C#: `out`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Permet à la méthode d'écrire le résultat dans le paramètre ; la méthode doit l'attribuer avant de revenir normalement. Dans le type générique, définit la covariance.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int number))
    System.Console.WriteLine(number);
```

Résultat:

```text
12
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
Method(out value) / interface IProducer<out T>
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
        if (int.TryParse("42", out int number)) Console.WriteLine(number);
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
        IProducer<string> text = new TextProducer();
        IProducer<object> value = text;
        Console.WriteLine(value.Create());
    }
}
public interface IProducer<out T> { T Create(); }
public class TextProducer : IProducer<string> { public string Create() => "ore"; }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out).
