[Українська](CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [English](EN-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Français](FR-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Español](ES-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer-Collaboration)

# `using System.Net.PeerToPeer.Collaboration;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Names historical peer-collaboration permissions.

Representative type `PeerCollaborationPermission`.

## When to use it

Look up `PeerCollaborationPermission` when auditing a legacy Windows integration for peer contacts and invitations.

## Availability in the engine

- Additional assembly reference required `using System.Net.PeerToPeer.Collaboration;`
- Assemblies `System.Security.Permissions.dll`
- Assembly forwards types to another DLL `System.Security.Permissions.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Related topics

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
