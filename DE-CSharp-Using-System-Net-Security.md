[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Konfiguriert TLS und die Authentifizierung gesicherter Streams.

Beispieltyp `SslClientAuthenticationOptions`.

## Wann verwenden

Setzen Sie bei direktem Client-TLS über `SslStream` den erwarteten DNS-Namen des Servers in `SslClientAuthenticationOptions.TargetHost`.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Security;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
