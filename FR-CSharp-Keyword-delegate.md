[Українська](CSharp-Keyword-delegate) · [Русский](RU-CSharp-Keyword-delegate) · [English](EN-CSharp-Keyword-delegate) · [Deutsch](DE-CSharp-Keyword-delegate) · [Français](FR-CSharp-Keyword-delegate) · [Italiano](IT-CSharp-Keyword-delegate) · [Español](ES-CSharp-Keyword-delegate) · [繁體中文](ZH-TW-CSharp-Keyword-delegate) · [日本語](JA-CSharp-Keyword-delegate) · [한국어](KO-CSharp-Keyword-delegate)

# C#: `delegate`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Déclare un type de référence appelable ou une méthode anonyme ; délégué* décrit un pointeur de fonction dans un code non sécurisé.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Twice twice = value => value * 2;
System.Console.WriteLine(twice(4));
delegate int Twice(int value);
```

Résultat:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
delegate ReturnType Name(...); / delegate(...) { ... } / delegate*<...>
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
        Transform change = value => value * 2;
        Console.WriteLine(change(4));
    }
}
public delegate int Transform(int value);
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
        Func<int, int> square = delegate(int value) { return value * value; };
        Action<string> report = text => Console.WriteLine(text);
        report(square(3).ToString());
    }
}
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
        Change increment = (ref value) => value++;
        int number = 4; increment(ref number);
        Console.WriteLine(number);
    }
}
public delegate void Change(ref int value);
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
