[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Erstellt HTTP-Anfragen und liest Antworten mit Unterstützung für Abbruch und Streaming.

Beispieltyp `HttpClient`.

## Wann verwenden

Erstellen Sie ein `HttpRequestMessage`, um Methode, URL oder Header vor dem Versand über einen wiederverwendeten `HttpClient` festzulegen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Http.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
