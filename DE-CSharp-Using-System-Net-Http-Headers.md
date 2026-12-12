[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Analysiert und formatiert typisierte HTTP-Header.

Beispieltyp `MediaTypeHeaderValue`.

## Wann verwenden

Lesen Sie Medientyp und Zeichencodierung eines empfangenen `Content-Type`-Headers mit `MediaTypeHeaderValue` getrennt aus.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http.Headers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Http.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
