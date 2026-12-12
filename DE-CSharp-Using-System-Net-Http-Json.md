[Українська](CSharp-Using-System-Net-Http-Json) · [Русский](RU-CSharp-Using-System-Net-Http-Json) · [English](EN-CSharp-Using-System-Net-Http-Json) · [Deutsch](DE-CSharp-Using-System-Net-Http-Json) · [Français](FR-CSharp-Using-System-Net-Http-Json) · [Italiano](IT-CSharp-Using-System-Net-Http-Json) · [Español](ES-CSharp-Using-System-Net-Http-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Json) · [日本語](JA-CSharp-Using-System-Net-Http-Json) · [한국어](KO-CSharp-Using-System-Net-Http-Json)

# `using System.Net.Http.Json;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Serialisiert HTTP-Anfragetexte und deserialisiert JSON-Antworten.

Beispieltyp `JsonContent`.

## Wann verwenden

Wandeln Sie mit `JsonContent.Create` typisierte Nutzdaten in einen HTTP-JSON-Body um und prüfen Sie das Ergebnis vor dem Versand.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http.Json;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.Json.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
