[Українська](CSharp-Using-System-Net-PeerToPeer) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer) · [English](EN-CSharp-Using-System-Net-PeerToPeer) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer) · [Français](FR-CSharp-Using-System-Net-PeerToPeer) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer) · [Español](ES-CSharp-Using-System-Net-PeerToPeer) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer)

# `using System.Net.PeerToPeer;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält veraltete PNRP-Berechtigungsmetadaten für historische Assemblies.

Beispieltyp `PnrpPermission`.

## Wann verwenden

Prüfen Sie beim Portieren von .NET-Framework-Code, der Peernamen per PNRP registrierte, die Werte von `PnrpScope`.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Net.PeerToPeer;`
- Assemblys `System.Security.Permissions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
