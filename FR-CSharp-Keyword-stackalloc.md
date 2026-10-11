[Українська](CSharp-Keyword-stackalloc) · [Русский](RU-CSharp-Keyword-stackalloc) · [English](EN-CSharp-Keyword-stackalloc) · [Deutsch](DE-CSharp-Keyword-stackalloc) · [Français](FR-CSharp-Keyword-stackalloc) · [Italiano](IT-CSharp-Keyword-stackalloc) · [Español](ES-CSharp-Keyword-stackalloc) · [繁體中文](ZH-TW-CSharp-Keyword-stackalloc) · [日本語](JA-CSharp-Keyword-stackalloc) · [한국어](KO-CSharp-Keyword-stackalloc)

# C#: `stackalloc`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Alloue un tampon sur la pile de l'appel en cours ; permet la forme d'un pointeur ou d'une étendue. La taille du tampon doit être limitée.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Span<int> values = stackalloc int[] { 2, 3 };
System.Console.WriteLine(values[0] + values[1]);
```

Résultat:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
Span<int> values = stackalloc int[3];
```

Dans .csproj, définissez <AllowUnsafeBlocks>true</AllowUnsafeBlocks>. Pour les données gérées, il est généralement plus facile de travailler via Span<T> sans pointeurs bruts.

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        Span<int> values = stackalloc int[3];
        values[0] = 2; values[1] = 4; values[2] = 8;
        int sum = 0; foreach (int value in values) sum += value;
        Console.WriteLine(sum);
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/stackalloc).
