[Українська](CSharp-Using-System-Text-Json-Serialization-Metadata) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization-Metadata) · [English](EN-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Français](FR-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Español](ES-CSharp-Using-System-Text-Json-Serialization-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization-Metadata) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization-Metadata) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization-Metadata)

# `using System.Text.Json.Serialization.Metadata;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Customizes the reflected contract used by the JSON serializer.

Representative type `DefaultJsonTypeInfoResolver`.

## When to use it

Use `DefaultJsonTypeInfoResolver` when diagnostics or serializer customization need the type contract visible to `JsonSerializer`.

## Availability in the engine

- Explicit directive `using System.Text.Json.Serialization.Metadata;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Text.Json.dll`

## Quick example · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

## Related topics

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
