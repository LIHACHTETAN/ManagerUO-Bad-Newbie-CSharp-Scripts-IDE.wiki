[Українська](CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [English](EN-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Français](FR-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Español](ES-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer-Collaboration)

# `using System.Net.PeerToPeer.Collaboration;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene permisos antiguos de colaboración entre pares.

Tipo representativo `PeerCollaborationPermission`.

## Cuándo usarlo

Consulta `PeerCollaborationPermission` al auditar una integración antigua de Windows para contactos e invitaciones entre pares.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Net.PeerToPeer.Collaboration;`
- Ensamblados `System.Security.Permissions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Temas relacionados

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
