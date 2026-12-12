[Українська](CSharp-Using-System-Text-Json-Nodes) · [Русский](RU-CSharp-Using-System-Text-Json-Nodes) · [English](EN-CSharp-Using-System-Text-Json-Nodes) · [Deutsch](DE-CSharp-Using-System-Text-Json-Nodes) · [Français](FR-CSharp-Using-System-Text-Json-Nodes) · [Italiano](IT-CSharp-Using-System-Text-Json-Nodes) · [Español](ES-CSharp-Using-System-Text-Json-Nodes) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Nodes) · [日本語](JA-CSharp-Using-System-Text-Json-Nodes) · [한국어](KO-CSharp-Using-System-Text-Json-Nodes)

# `using System.Text.Json.Nodes;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Provides an editable JSON tree for local updates.

Representative type `JsonObject`.

## When to use it

Use `JsonObject` when updating a field in an in-memory JSON object before writing its full structure again.

## Availability in the engine

- Explicit directive `using System.Text.Json.Nodes;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Text.Json.dll`

## Quick example · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

## Related topics

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
