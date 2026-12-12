[Українська](CSharp-Using-System-Security-Cryptography-Pkcs) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Pkcs) · [English](EN-CSharp-Using-System-Security-Cryptography-Pkcs) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Pkcs) · [Français](FR-CSharp-Using-System-Security-Cryptography-Pkcs) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Pkcs) · [Español](ES-CSharp-Using-System-Security-Cryptography-Pkcs) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Pkcs) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Pkcs) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Pkcs)

# `using System.Security.Cryptography.Pkcs;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Représente les messages CMS/PKCS #7 signés ou enveloppés.

Type représentatif `SignedCms`.

## Quand l’utiliser

Utilisez `SignedCms` pour vérifier la signature du contenu reçu dans un conteneur CMS ou PKCS#7.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Security.Cryptography.Pkcs;`
- Assemblages `System.Security.Cryptography.Pkcs.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Cryptography.Pkcs.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

## Rubriques associées

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
