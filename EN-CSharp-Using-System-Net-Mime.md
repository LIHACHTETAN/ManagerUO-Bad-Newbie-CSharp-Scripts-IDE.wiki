[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Describes MIME content types, attachment disposition and transfer encodings.

Representative type `ContentType`.

## When to use it

Use `ContentType` to parse the MIME declaration of a text attachment and keep its `charset` value separately.

## Availability in the engine

- Explicit directive `using System.Net.Mime;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Mail.dll`
- Assembly forwards types to another DLL `System.Net.Mail.dll`

## Quick example · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## Related topics

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
