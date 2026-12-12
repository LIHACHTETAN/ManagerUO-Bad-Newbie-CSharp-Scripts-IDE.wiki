[Українська](CSharp-Using-ClassicUO-IO) · [Русский](RU-CSharp-Using-ClassicUO-IO) · [English](EN-CSharp-Using-ClassicUO-IO) · [Deutsch](DE-CSharp-Using-ClassicUO-IO) · [Français](FR-CSharp-Using-ClassicUO-IO) · [Italiano](IT-CSharp-Using-ClassicUO-IO) · [Español](ES-CSharp-Using-ClassicUO-IO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO) · [日本語](JA-CSharp-Using-ClassicUO-IO) · [한국어](KO-CSharp-Using-ClassicUO-IO)

# `using ClassicUO.IO;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lecteurs et rédacteurs d’octets, structures d’archives du jeu.

Type représentatif `StackDataReader`.

## Quand l’utiliser

Décodez les champs d’un format binaire connu dans l’ordre des octets spécifié.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.IO;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.IO.dll`

## Exemple court · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
