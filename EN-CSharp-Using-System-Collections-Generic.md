[Українська](CSharp-Using-System-Collections-Generic) · [Русский](RU-CSharp-Using-System-Collections-Generic) · [English](EN-CSharp-Using-System-Collections-Generic) · [Deutsch](DE-CSharp-Using-System-Collections-Generic) · [Français](FR-CSharp-Using-System-Collections-Generic) · [Italiano](IT-CSharp-Using-System-Collections-Generic) · [Español](ES-CSharp-Using-System-Collections-Generic) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Generic) · [日本語](JA-CSharp-Using-System-Collections-Generic) · [한국어](KO-CSharp-Using-System-Collections-Generic)

# `using System.Collections.Generic;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Typed lists, dictionaries, sets, queues and their interfaces.

Representative type `Dictionary<TKey,TValue>`.

## When to use it

Map one item identifier to one name and handle missing identifiers with TryGetValue.

## Availability in the engine

- Imported automatically in .csx `using System.Collections.Generic;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Collections.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Collections.Generic;

System.Console.WriteLine(typeof(Dictionary<string,int>).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Collections.Generic;

var names = new Dictionary<int, string> { [1] = "Iron" };
if (names.TryGetValue(1, out var name)) Console.WriteLine(name);
```

## Related topics

- [Microsoft Learn · System.Collections.Generic](https://learn.microsoft.com/dotnet/api/system.collections.generic?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-10.0`
