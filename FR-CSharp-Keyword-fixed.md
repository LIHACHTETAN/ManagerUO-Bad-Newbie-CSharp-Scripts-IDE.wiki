[Українська](CSharp-Keyword-fixed) · [Русский](RU-CSharp-Keyword-fixed) · [English](EN-CSharp-Keyword-fixed) · [Deutsch](DE-CSharp-Keyword-fixed) · [Français](FR-CSharp-Keyword-fixed) · [Italiano](IT-CSharp-Keyword-fixed) · [Español](ES-CSharp-Keyword-fixed) · [繁體中文](ZH-TW-CSharp-Keyword-fixed) · [日本語](JA-CSharp-Keyword-fixed) · [한국어](KO-CSharp-Keyword-fixed)

# C#: `fixed`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Pendant toute la durée du blocage, il maintient les données gérées immobiles pour pouvoir utiliser le pointeur ; tampon fixe — une déclaration distincte d'un champ de structure.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [3];
unsafe
{
    fixed (int* pointer = values) *pointer = 7;
}
System.Console.WriteLine(values[0]);
```

Activez `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` dans le projet. Le pointeur est valide uniquement dans la portée indiquée.

Résultat:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
fixed (Type* pointer = managedValue) { ... }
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
        string text = "ore";
        unsafe { fixed (char* pointer = text) Console.WriteLine(*pointer); }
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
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
        unsafe { Packet packet = default; packet.Bytes[0] = 7; Console.WriteLine(packet.Bytes[0]); }
    }
}
public unsafe struct Packet { public fixed byte Bytes[4]; }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/fixed).
