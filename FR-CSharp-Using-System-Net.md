[Українська](CSharp-Using-System-Net) · [Русский](RU-CSharp-Using-System-Net) · [English](EN-CSharp-Using-System-Net) · [Deutsch](DE-CSharp-Using-System-Net) · [Français](FR-CSharp-Using-System-Net) · [Italiano](IT-CSharp-Using-System-Net) · [Español](ES-CSharp-Using-System-Net) · [繁體中文](ZH-TW-CSharp-Using-System-Net) · [日本語](JA-CSharp-Using-System-Net) · [한국어](KO-CSharp-Using-System-Net)

# `using System.Net;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Représente les adresses IP, les points de terminaison, les cookies et les paramètres de connexion.

Type représentatif `IPAddress`.

## Quand l’utiliser

Pour un service de test limité aux connexions locales, choisissez `IPAddress.Loopback` et un port dans un `IPEndPoint`.

## Disponibilité dans le moteur

- Directive explicite `using System.Net;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

## Rubriques associées

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
