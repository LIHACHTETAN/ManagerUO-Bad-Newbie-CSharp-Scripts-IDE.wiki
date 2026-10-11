[Українська](CSharp-Operator-Bitwise) · [Русский](RU-CSharp-Operator-Bitwise) · [English](EN-CSharp-Operator-Bitwise) · [Deutsch](DE-CSharp-Operator-Bitwise) · [Français](FR-CSharp-Operator-Bitwise) · [Italiano](IT-CSharp-Operator-Bitwise) · [Español](ES-CSharp-Operator-Bitwise) · [繁體中文](ZH-TW-CSharp-Operator-Bitwise) · [日本語](JA-CSharp-Operator-Bitwise) · [한국어](KO-CSharp-Operator-Bitwise)

# Morceaux et glissements de terrain

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Gère des bits d’entiers. >> pour signé, la valeur stocke le signe ; >>> effectue un décalage avec remplissage de zéros non signé.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int flags = 1 | 2;
System.Console.WriteLine(flags & 2);
```

Résultat:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
mask & flag / value << count / value >>> count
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
        int flags = 0b0101;
        Console.WriteLine($"{flags & 0b0011}:{flags | 0b0010}:{flags ^ 0b0001}:{~flags}");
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
        int value = -8;
        Console.WriteLine($"{value << 1}:{value >> 1}:{value >>> 1}");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/bitwise-and-shift-operators).
