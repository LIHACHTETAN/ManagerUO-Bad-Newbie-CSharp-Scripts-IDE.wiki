[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Steuert JSON-Namen, Konverter und per Quellcodegenerator erstellte Verträge.

Beispieltyp `JsonPropertyNameAttribute`.

## Wann verwenden

Setzen Sie `JsonPropertyName`, wenn ein JSON-Feld seinen extern vereinbarten Namen nach einer C#-Umbenennung behalten soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Serialization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## Verwandte Themen

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
