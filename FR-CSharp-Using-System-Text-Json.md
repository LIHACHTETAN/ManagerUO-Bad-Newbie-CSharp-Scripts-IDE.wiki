[Українська](CSharp-Using-System-Text-Json) · [Русский](RU-CSharp-Using-System-Text-Json) · [English](EN-CSharp-Using-System-Text-Json) · [Deutsch](DE-CSharp-Using-System-Text-Json) · [Français](FR-CSharp-Using-System-Text-Json) · [Italiano](IT-CSharp-Using-System-Text-Json) · [Español](ES-CSharp-Using-System-Text-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json) · [日本語](JA-CSharp-Using-System-Text-Json) · [한국어](KO-CSharp-Using-System-Text-Json)

# `using System.Text.Json;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lit le JSON structuré et sérialise les objets .NET ordinaires.

Type représentatif `JsonDocument`.

## Quand l’utiliser

Utilisez `JsonDocument` pour lire quelques propriétés JSON, puis libérez le document après l’inspection.

## Disponibilité dans le moteur

- Directive explicite `using System.Text.Json;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

## Exemple court · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

## Rubriques associées

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
