[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Analyse et met en forme les en-têtes HTTP typés.

Type représentatif `MediaTypeHeaderValue`.

## Quand l’utiliser

Utilisez `MediaTypeHeaderValue` pour lire séparément le type de média et l’encodage de caractères d’un en-tête `Content-Type` reçu.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Http.Headers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Http.dll`

## Exemple court · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
