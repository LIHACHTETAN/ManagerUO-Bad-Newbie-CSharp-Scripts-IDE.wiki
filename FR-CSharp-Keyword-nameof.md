[Українська](CSharp-Keyword-nameof) · [Русский](RU-CSharp-Keyword-nameof) · [English](EN-CSharp-Keyword-nameof) · [Deutsch](DE-CSharp-Keyword-nameof) · [Français](FR-CSharp-Keyword-nameof) · [Italiano](IT-CSharp-Keyword-nameof) · [Español](ES-CSharp-Keyword-nameof) · [繁體中文](ZH-TW-CSharp-Keyword-nameof) · [日本語](JA-CSharp-Keyword-nameof) · [한국어](KO-CSharp-Keyword-nameof)

# C#: `nameof`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Crée une chaîne avec le nom du symbole au moment de la compilation ; utile pour rapporter et vérifier les arguments.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine(nameof(count));
```

Résultat:

```text
count
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
nameof(symbol)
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
        int amount = 3;
        Console.WriteLine($"{nameof(amount)}={amount}");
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
        Console.WriteLine(nameof(Profile.Name));
    }
}
public class Profile { public string Name { get; set; } = ""; }
```

## Exemple 3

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
        Console.WriteLine(nameof(List<>));
        Console.WriteLine(nameof(Dictionary<,>));
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/nameof).
