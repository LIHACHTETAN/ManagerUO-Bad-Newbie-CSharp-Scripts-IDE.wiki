[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt QUIC-Verbindungen und darin multiplexte Streams dar.

Beispieltyp `QuicConnection`.

## Wann verwenden

Prüfen Sie `QuicConnection.IsSupported`, bevor Sie QUIC wählen, und halten Sie bei fehlender Unterstützung ein alternatives Transportprotokoll bereit.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Quic;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Quic.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
