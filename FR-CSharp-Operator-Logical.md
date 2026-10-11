[Українська](CSharp-Operator-Logical) · [Русский](RU-CSharp-Operator-Logical) · [English](EN-CSharp-Operator-Logical) · [Deutsch](DE-CSharp-Operator-Logical) · [Français](FR-CSharp-Operator-Logical) · [Italiano](IT-CSharp-Operator-Logical) · [Español](ES-CSharp-Operator-Logical) · [繁體中文](ZH-TW-CSharp-Operator-Logical) · [日本語](JA-CSharp-Operator-Logical) · [한국어](KO-CSharp-Operator-Logical)

# Opérations logiques

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

&& et || peut manquer la bonne partie ; & et | calculer les deux. ! annule, ^ vérifie la différence des valeurs logiques.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

Résultat:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
!condition / left && right / left || right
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
        bool ready = true, blocked = false;
        Console.WriteLine($"{!blocked}:{ready && !blocked}:{ready || blocked}:{ready ^ blocked}");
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
        int calls = 0;
        bool Check() { calls++; return true; }
        bool shortResult = false && Check();
        bool fullResult = false & Check();
        Console.WriteLine($"{shortResult}:{fullResult}:{calls}");
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators).
