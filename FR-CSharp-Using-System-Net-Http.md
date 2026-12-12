[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Construit des requêtes HTTP et lit les réponses avec prise en charge de l’annulation et du traitement en flux.

Type représentatif `HttpClient`.

## Quand l’utiliser

Créez un `HttpRequestMessage` pour fixer la méthode, l’URL ou les en-têtes avant l’envoi via un `HttpClient` réutilisé.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Http;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Http.dll`

## Exemple court · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
