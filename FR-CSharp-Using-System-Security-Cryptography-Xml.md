[Українська](CSharp-Using-System-Security-Cryptography-Xml) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Xml) · [English](EN-CSharp-Using-System-Security-Cryptography-Xml) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Xml) · [Français](FR-CSharp-Using-System-Security-Cryptography-Xml) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Xml) · [Español](ES-CSharp-Using-System-Security-Cryptography-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Xml) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Xml) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Xml)

# `using System.Security.Cryptography.Xml;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des formats pour la signature et le chiffrement de documents XML.

Type représentatif `SignedXml`.

## Quand l’utiliser

Utilisez une `Reference` avec un identifiant d’élément si la signature XML couvre une partie précise du document.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Security.Cryptography.Xml;`
- Assemblages `System.Security.Cryptography.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

## Rubriques associées

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
