[Українська](CSharp-Keyword-operator) · [Русский](RU-CSharp-Keyword-operator) · [English](EN-CSharp-Keyword-operator) · [Deutsch](DE-CSharp-Keyword-operator) · [Français](FR-CSharp-Keyword-operator) · [Italiano](IT-CSharp-Keyword-operator) · [Español](ES-CSharp-Keyword-operator) · [繁體中文](ZH-TW-CSharp-Keyword-operator) · [日本語](JA-CSharp-Keyword-operator) · [한국어](KO-CSharp-Keyword-operator)

# C#: `operator`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Spécifie le comportement de fonctionnement pris en charge pour le type personnalisé. Le nombre de paramètres et la forme statique/instance dépendent de l'opérateur.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var sum = new Count(2) + new Count(3);
System.Console.WriteLine(sum.Value);
readonly record struct Count(int Value)
{
    public static Count operator +(Count a, Count b) => new(a.Value + b.Value);
}
```

Résultat:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
public static Type operator +(Type left, Type right) => ...;
```

Les opérateurs d'affectation composés en tant que membres d'instance et instance ++/-- sont ajoutés à C# 14. ==/!= et les comparaisons correspondantes nécessitent des déclarations par paires appropriées.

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
        Amount total = new Amount(2) + new Amount(3);
        Console.WriteLine(total.Value);
    }
}
public readonly record struct Amount(int Value) { public static Amount operator +(Amount left, Amount right) => new(left.Value + right.Value); }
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
        Counter value = new();
        value += 5; value++;
        Console.WriteLine(value.Value);
    }
}
public class Counter { public int Value { get; private set; } public void operator +=(int amount) { Value += amount; } public void operator ++() { Value++; } }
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
        Flag value = new(true);
        if (value) Console.WriteLine("Enabled");
    }
}
public readonly record struct Flag(bool Enabled) { public static bool operator true(Flag value) => value.Enabled; public static bool operator false(Flag value) => !value.Enabled; }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading).
