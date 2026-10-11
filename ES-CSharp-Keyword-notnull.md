[Українська](CSharp-Keyword-notnull) · [Русский](RU-CSharp-Keyword-notnull) · [English](EN-CSharp-Keyword-notnull) · [Deutsch](DE-CSharp-Keyword-notnull) · [Français](FR-CSharp-Keyword-notnull) · [Italiano](IT-CSharp-Keyword-notnull) · [Español](ES-CSharp-Keyword-notnull) · [繁體中文](ZH-TW-CSharp-Keyword-notnull) · [日本語](JA-CSharp-Keyword-notnull) · [한국어](KO-CSharp-Keyword-notnull)

# C#: `notnull`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Restricción genérica para un tipo que no debe aceptar valores NULL. Las infracciones se evalúan mediante un análisis que acepta valores NULL, no mediante una exclusión automática del tiempo de ejecución.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) where T : notnull => value;
System.Console.WriteLine(Echo("ore"));
```

Resultado:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
where T : notnull
```

## Ejemplo 1: forma básica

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

## Ejemplo 2: otra forma práctica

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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#notnull-constraint).
