[Українська](CSharp-Using-System-Net-PeerToPeer) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer) · [English](EN-CSharp-Using-System-Net-PeerToPeer) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer) · [Français](FR-CSharp-Using-System-Net-PeerToPeer) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer) · [Español](ES-CSharp-Using-System-Net-PeerToPeer) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer)

# `using System.Net.PeerToPeer;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les métadonnées d’autorisation PNRP obsolètes des anciens assemblys.

Type représentatif `PnrpPermission`.

## Quand l’utiliser

Consultez `PnrpScope` lors du portage de code .NET Framework qui enregistrait des noms de pairs par PNRP.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Net.PeerToPeer;`
- Assemblages `System.Security.Permissions.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

## Rubriques associées

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
