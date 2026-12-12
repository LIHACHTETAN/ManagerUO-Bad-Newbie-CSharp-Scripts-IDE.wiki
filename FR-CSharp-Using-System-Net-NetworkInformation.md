[Українська](CSharp-Using-System-Net-NetworkInformation) · [Русский](RU-CSharp-Using-System-Net-NetworkInformation) · [English](EN-CSharp-Using-System-Net-NetworkInformation) · [Deutsch](DE-CSharp-Using-System-Net-NetworkInformation) · [Français](FR-CSharp-Using-System-Net-NetworkInformation) · [Italiano](IT-CSharp-Using-System-Net-NetworkInformation) · [Español](ES-CSharp-Using-System-Net-NetworkInformation) · [繁體中文](ZH-TW-CSharp-Using-System-Net-NetworkInformation) · [日本語](JA-CSharp-Using-System-Net-NetworkInformation) · [한국어](KO-CSharp-Using-System-Net-NetworkInformation)

# `using System.Net.NetworkInformation;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Modélise les adresses des interfaces réseau et récupère les statistiques locales.

Type représentatif `PhysicalAddress`.

## Quand l’utiliser

Utilisez `PhysicalAddress.Parse` dans un outil de diagnostic pour valider une adresse MAC connue, puis vérifiez sa longueur en octets.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.NetworkInformation;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

## Rubriques associées

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
