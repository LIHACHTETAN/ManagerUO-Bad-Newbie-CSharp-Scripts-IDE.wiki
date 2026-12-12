[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Controls JSON names, converters and source-generated contracts.

Representative type `JsonPropertyNameAttribute`.

## When to use it

Set `JsonPropertyName` when a JSON field must keep its agreed external name even if the C# property is renamed.

## Availability in the engine

- Explicit directive `using System.Text.Json.Serialization;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Text.Json.dll`

## Quick example · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## Related topics

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
