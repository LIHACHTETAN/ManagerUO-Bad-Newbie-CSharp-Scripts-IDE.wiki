[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Beschreibt MIME-Inhaltstypen, die Darstellung von Anlagen und Übertragungscodierungen.

Beispieltyp `ContentType`.

## Wann verwenden

Analysieren Sie die MIME-Angabe eines Textanhangs mit `ContentType` und speichern Sie `charset` gesondert.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Mime;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Mail.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Mail.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
