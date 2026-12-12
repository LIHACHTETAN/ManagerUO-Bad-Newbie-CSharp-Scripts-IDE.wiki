[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Configure TLS et l’authentification des flux sécurisés.

Type représentatif `SslClientAuthenticationOptions`.

## Quand l’utiliser

Lorsque l’application gère TLS côté client via `SslStream`, indiquez le nom DNS attendu du serveur dans `SslClientAuthenticationOptions.TargetHost`.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Security;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Primitives.dll`, `System.Net.Security.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Exemple court · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
