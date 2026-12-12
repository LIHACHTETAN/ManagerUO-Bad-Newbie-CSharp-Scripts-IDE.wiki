[Українська](CSharp-Using-System-Threading-Tasks-Sources) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Sources) · [English](EN-CSharp-Using-System-Threading-Tasks-Sources) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Sources) · [Français](FR-CSharp-Using-System-Threading-Tasks-Sources) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Sources) · [Español](ES-CSharp-Using-System-Threading-Tasks-Sources) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Sources) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Sources) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Sources)

# `using System.Threading.Tasks.Sources;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains low-level schedulable sources of ValueTask results.

Representative type `ManualResetValueTaskSourceCore<int>`.

## When to use it

When implementing a reusable `ValueTask` source, carry `Version` in the token and call `Reset` after the consumer has read the result.

## Availability in the engine

- Explicit directive `using System.Threading.Tasks.Sources;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

## Related topics

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
