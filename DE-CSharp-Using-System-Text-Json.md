[Українська](CSharp-Using-System-Text-Json) · [Русский](RU-CSharp-Using-System-Text-Json) · [English](EN-CSharp-Using-System-Text-Json) · [Deutsch](DE-CSharp-Using-System-Text-Json) · [Français](FR-CSharp-Using-System-Text-Json) · [Italiano](IT-CSharp-Using-System-Text-Json) · [Español](ES-CSharp-Using-System-Text-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json) · [日本語](JA-CSharp-Using-System-Text-Json) · [한국어](KO-CSharp-Using-System-Text-Json)

# `using System.Text.Json;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest strukturiertes JSON und serialisiert gewöhnliche .NET-Objekte.

Beispieltyp `JsonDocument`.

## Wann verwenden

Lesen Sie mit `JsonDocument` einzelne JSON-Eigenschaften und geben Sie das Dokument danach frei.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Json;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.Json.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

## Verwandte Themen

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
