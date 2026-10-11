[Українська](CSharp-Operator-Arithmetic) · [Русский](RU-CSharp-Operator-Arithmetic) · [English](EN-CSharp-Operator-Arithmetic) · [Deutsch](DE-CSharp-Operator-Arithmetic) · [Français](FR-CSharp-Operator-Arithmetic) · [Italiano](IT-CSharp-Operator-Arithmetic) · [Español](ES-CSharp-Operator-Arithmetic) · [繁體中文](ZH-TW-CSharp-Operator-Arithmetic) · [日本語](JA-CSharp-Operator-Arithmetic) · [한국어](KO-CSharp-Operator-Arithmetic)

# Arithmétique

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Calcule la somme, la différence, le produit, le quotient et le reste. La division entière supprime la partie fractionnaire ; unaire +/− définit le signe.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(7 / 2);
double quotient = 7.0 / 2;
System.Console.WriteLine(quotient.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Résultat:

```text
3
3.5
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
left + right / left % right / -value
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
        int left = 17, right = 5;
        Console.WriteLine($"{left + right}:{left - right}:{left * right}:{left / right}:{left % right}");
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
        double value = 17.0 / 5.0;
        Console.WriteLine($"{+value}:{-value}:{Math.Round(value, 2)}");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators).
