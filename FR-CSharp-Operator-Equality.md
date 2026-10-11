[Українська](CSharp-Operator-Equality) · [Русский](RU-CSharp-Operator-Equality) · [English](EN-CSharp-Operator-Equality) · [Deutsch](DE-CSharp-Operator-Equality) · [Français](FR-CSharp-Operator-Equality) · [Italiano](IT-CSharp-Operator-Equality) · [Español](ES-CSharp-Operator-Equality) · [繁體中文](ZH-TW-CSharp-Operator-Equality) · [日本語](JA-CSharp-Operator-Equality) · [한국어](KO-CSharp-Operator-Equality)

# Égalité

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Vérifie l’égalité ou l’inégalité. Pour les classes, la comparaison normale vérifie souvent les références ; string et record ont un comportement par valeur.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string first = "ore";
string second = new string(['o', 'r', 'e']);
System.Console.WriteLine(first == second);
```

Résultat:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
left == right / left != right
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
        string left = "ore", right = new string(['o', 'r', 'e']);
        Console.WriteLine(left == right);
        Console.WriteLine(left != "wood");
    }
}
```

## Exemple 2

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
        Point first = new(1, 2), second = new(1, 2);
        Console.WriteLine(first == second);
    }
}
public readonly record struct Point(int X, int Y);
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators).
