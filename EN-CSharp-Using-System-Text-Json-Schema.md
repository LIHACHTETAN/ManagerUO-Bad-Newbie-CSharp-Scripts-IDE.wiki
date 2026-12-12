[Українська](CSharp-Using-System-Text-Json-Schema) · [Русский](RU-CSharp-Using-System-Text-Json-Schema) · [English](EN-CSharp-Using-System-Text-Json-Schema) · [Deutsch](DE-CSharp-Using-System-Text-Json-Schema) · [Français](FR-CSharp-Using-System-Text-Json-Schema) · [Italiano](IT-CSharp-Using-System-Text-Json-Schema) · [Español](ES-CSharp-Using-System-Text-Json-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Schema) · [日本語](JA-CSharp-Using-System-Text-Json-Schema) · [한국어](KO-CSharp-Using-System-Text-Json-Schema)

# `using System.Text.Json.Schema;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exports JSON Schema that describes a .NET serialization contract.

Representative type `JsonSchemaExporter`.

## When to use it

Use `JsonSchemaExporter` when documentation or validation needs a type's JSON shape under the current serializer options.

## Availability in the engine

- Explicit directive `using System.Text.Json.Schema;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Text.Json.dll`

## Quick example · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

## Related topics

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
