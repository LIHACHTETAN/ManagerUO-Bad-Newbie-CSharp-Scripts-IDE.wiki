[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les éléments du protocole du canal interne de l’adaptateur client.

Type représentatif `PacketTypes`.

## Quand l’utiliser

Vérifiez `PacketTypes` lors de la maintenance des deux extrémités du canal interne de l’adaptateur pour confirmer que les types de messages correspondent.

## Disponibilité dans le moteur

- Directive explicite `using CUO_APINetPipes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `cuoapi.dll`

## Exemple court · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
