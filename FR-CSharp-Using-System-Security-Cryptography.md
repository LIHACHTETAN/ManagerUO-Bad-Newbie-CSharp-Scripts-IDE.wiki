[Українська](CSharp-Using-System-Security-Cryptography) · [Русский](RU-CSharp-Using-System-Security-Cryptography) · [English](EN-CSharp-Using-System-Security-Cryptography) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography) · [Français](FR-CSharp-Using-System-Security-Cryptography) · [Italiano](IT-CSharp-Using-System-Security-Cryptography) · [Español](ES-CSharp-Using-System-Security-Cryptography) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography) · [日本語](JA-CSharp-Using-System-Security-Cryptography) · [한국어](KO-CSharp-Using-System-Security-Cryptography)

# `using System.Security.Cryptography;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des fonctions de hachage, des valeurs aléatoires sûres et des primitives de chiffrement.

Type représentatif `SHA256`.

## Quand l’utiliser

Calculez l’empreinte des octets avec `SHA256.HashData` et comparez-la à une valeur attendue de source fiable.

## Disponibilité dans le moteur

- Directive explicite `using System.Security.Cryptography;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

## Exemple court · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

## Rubriques associées

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
