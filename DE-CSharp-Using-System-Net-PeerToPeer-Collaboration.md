[Українська](CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [English](EN-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Français](FR-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Español](ES-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer-Collaboration)

# `using System.Net.PeerToPeer.Collaboration;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält frühere Berechtigungen für die Peer-to-Peer-Zusammenarbeit.

Beispieltyp `PeerCollaborationPermission`.

## Wann verwenden

Schlagen Sie bei der Prüfung einer älteren Windows-Integration für Peerkontakte und Einladungen `PeerCollaborationPermission` nach.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Net.PeerToPeer.Collaboration;`
- Assemblys `System.Security.Permissions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
