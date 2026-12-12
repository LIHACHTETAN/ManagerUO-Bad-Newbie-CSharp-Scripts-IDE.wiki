[Українська](CSharp-Using-System-IO-Pipelines) · [Русский](RU-CSharp-Using-System-IO-Pipelines) · [English](EN-CSharp-Using-System-IO-Pipelines) · [Deutsch](DE-CSharp-Using-System-IO-Pipelines) · [Français](FR-CSharp-Using-System-IO-Pipelines) · [Italiano](IT-CSharp-Using-System-IO-Pipelines) · [Español](ES-CSharp-Using-System-IO-Pipelines) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipelines) · [日本語](JA-CSharp-Using-System-IO-Pipelines) · [한국어](KO-CSharp-Using-System-IO-Pipelines)

# `using System.IO.Pipelines;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Connects producers and consumers of buffered byte sequences.

Representative type `Pipe`.

## When to use it

Use `Pipe` when one component produces chunks of bytes and another parses them incrementally, then call `AdvanceTo` to mark bytes already consumed.

## Availability in the engine

- Explicit directive `using System.IO.Pipelines;`
- Graphical client, Background session, Offline editor
- Assemblies `System.IO.Pipelines.dll`

## Quick example · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

## Related topics

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
