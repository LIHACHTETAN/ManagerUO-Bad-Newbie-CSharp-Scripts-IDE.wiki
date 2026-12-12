[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Décrit les types de contenu MIME, la disposition des pièces jointes et les encodages de transfert.

Type représentatif `ContentType`.

## Quand l’utiliser

Analysez la déclaration MIME d’une pièce jointe texte avec `ContentType` et conservez séparément la valeur de `charset`.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Mime;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Mail.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Mail.dll`

## Exemple court · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
