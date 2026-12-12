[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lit et gère les certificats X.509, les demandes et les chaînes de certificats.

Type représentatif `X509Certificate2`.

## Quand l’utiliser

Utilisez `X500DistinguishedName` pour représenter ou inspecter le sujet X.509 avant la validation du certificat.

## Disponibilité dans le moteur

- Directive explicite `using System.Security.Cryptography.X509Certificates;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Security.Cryptography.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## Exemple court · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
