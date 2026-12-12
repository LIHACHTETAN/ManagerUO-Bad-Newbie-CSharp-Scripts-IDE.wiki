[Українська](CSharp-Using-System-Net-NetworkInformation) · [Русский](RU-CSharp-Using-System-Net-NetworkInformation) · [English](EN-CSharp-Using-System-Net-NetworkInformation) · [Deutsch](DE-CSharp-Using-System-Net-NetworkInformation) · [Français](FR-CSharp-Using-System-Net-NetworkInformation) · [Italiano](IT-CSharp-Using-System-Net-NetworkInformation) · [Español](ES-CSharp-Using-System-Net-NetworkInformation) · [繁體中文](ZH-TW-CSharp-Using-System-Net-NetworkInformation) · [日本語](JA-CSharp-Using-System-Net-NetworkInformation) · [한국어](KO-CSharp-Using-System-Net-NetworkInformation)

# `using System.Net.NetworkInformation;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Modelliert Adressen von Netzwerkschnittstellen und liest lokale Statistiken aus.

Beispieltyp `PhysicalAddress`.

## Wann verwenden

Nutzen Sie `PhysicalAddress.Parse`, um in einem Diagnosewerkzeug eine bekannte MAC-Adresse zu prüfen und die resultierende Byteanzahl zu kontrollieren.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.NetworkInformation;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
