[Українська](CSharp-Keyword-notnull) · [Русский](RU-CSharp-Keyword-notnull) · [English](EN-CSharp-Keyword-notnull) · [Deutsch](DE-CSharp-Keyword-notnull) · [Français](FR-CSharp-Keyword-notnull) · [Italiano](IT-CSharp-Keyword-notnull) · [Español](ES-CSharp-Keyword-notnull) · [繁體中文](ZH-TW-CSharp-Keyword-notnull) · [日本語](JA-CSharp-Keyword-notnull) · [한국어](KO-CSharp-Keyword-notnull)

# C#: `notnull`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Restriction générique pour un type qui doit être non nullable. Les violations sont évaluées par une analyse nullable, et non par une exclusion automatique de l'exécution.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) where T : notnull => value;
System.Console.WriteLine(Echo("ore"));
```

Résultat:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
where T : notnull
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
        Console.WriteLine(Values.Identity("ore"));
    }
}
public static class Values { public static T Identity<T>(T value) where T : notnull => value; }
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
        Storage<int> storage = new();
        storage.Put(1, "ore");
        Console.WriteLine(storage.Get(1));
    }
}
public class Storage<TKey> where TKey : notnull { private readonly Dictionary<TKey, string> values = new(); public void Put(TKey key, string value) { values[key] = value; } public string Get(TKey key) => values[key]; }
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#notnull-constraint).
