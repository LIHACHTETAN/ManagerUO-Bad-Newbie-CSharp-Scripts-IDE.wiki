[Українська](CSharp-Using-System-Text-Json-Schema) · [Русский](RU-CSharp-Using-System-Text-Json-Schema) · [English](EN-CSharp-Using-System-Text-Json-Schema) · [Deutsch](DE-CSharp-Using-System-Text-Json-Schema) · [Français](FR-CSharp-Using-System-Text-Json-Schema) · [Italiano](IT-CSharp-Using-System-Text-Json-Schema) · [Español](ES-CSharp-Using-System-Text-Json-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Schema) · [日本語](JA-CSharp-Using-System-Text-Json-Schema) · [한국어](KO-CSharp-Using-System-Text-Json-Schema)

# `using System.Text.Json.Schema;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Exportiert ein JSON-Schema, das einen .NET-Serialisierungsvertrag beschreibt.

Beispieltyp `JsonSchemaExporter`.

## Wann verwenden

Ermitteln Sie mit `JsonSchemaExporter` die JSON-Struktur eines Typs für die aktuellen Serialisiereroptionen, etwa zur Dokumentation oder Validierung.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Schema;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

## Verwandte Themen

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
