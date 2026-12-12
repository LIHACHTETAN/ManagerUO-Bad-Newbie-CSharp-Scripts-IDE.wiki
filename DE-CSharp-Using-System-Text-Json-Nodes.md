[Українська](CSharp-Using-System-Text-Json-Nodes) · [Русский](RU-CSharp-Using-System-Text-Json-Nodes) · [English](EN-CSharp-Using-System-Text-Json-Nodes) · [Deutsch](DE-CSharp-Using-System-Text-Json-Nodes) · [Français](FR-CSharp-Using-System-Text-Json-Nodes) · [Italiano](IT-CSharp-Using-System-Text-Json-Nodes) · [Español](ES-CSharp-Using-System-Text-Json-Nodes) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Nodes) · [日本語](JA-CSharp-Using-System-Text-Json-Nodes) · [한국어](KO-CSharp-Using-System-Text-Json-Nodes)

# `using System.Text.Json.Nodes;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt einen bearbeitbaren JSON-Baum für gezielte Änderungen bereit.

Beispieltyp `JsonObject`.

## Wann verwenden

Ändern Sie mit `JsonObject` ein Feld im Speicher, bevor Sie die gesamte JSON-Struktur erneut schreiben.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json.Nodes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

## Verwandte Themen

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
