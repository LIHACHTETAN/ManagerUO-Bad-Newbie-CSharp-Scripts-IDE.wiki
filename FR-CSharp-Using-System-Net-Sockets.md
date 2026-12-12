[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Modélise les points de terminaison de transport et les clients ou serveurs bas niveau utilisant des sockets.

Type représentatif `Socket`.

## Quand l’utiliser

Utilisez `Socket` si un protocole exige de contrôler la famille d’adresses, le type de flux et les entrées-sorties TCP.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Sockets;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Exemple court · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
