[Українська](CSharp-Operator-Comparison) · [Русский](RU-CSharp-Operator-Comparison) · [English](EN-CSharp-Operator-Comparison) · [Deutsch](DE-CSharp-Operator-Comparison) · [Français](FR-CSharp-Operator-Comparison) · [Italiano](IT-CSharp-Operator-Comparison) · [Español](ES-CSharp-Operator-Comparison) · [繁體中文](ZH-TW-CSharp-Operator-Comparison) · [日本語](JA-CSharp-Operator-Comparison) · [한국어](KO-CSharp-Operator-Comparison)

# Comparaison

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Compare l'ordre des valeurs numériques et renvoie bool. Les opérateurs peuvent être déclarés pour les types d'utilisateurs.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine(count > 2);
```

Résultat:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
left < right / left >= right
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
        int value = 12;
        Console.WriteLine($"{value < 15}:{value > 5}:{value <= 12}:{value >= 12}");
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
        decimal balance = 12.5M, price = 8M;
        Console.WriteLine(balance >= price ? "Enough" : "Missing");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/comparison-operators).
