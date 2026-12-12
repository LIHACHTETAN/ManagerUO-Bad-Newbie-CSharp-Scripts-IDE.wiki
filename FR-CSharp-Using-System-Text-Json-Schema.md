[Українська](CSharp-Using-System-Text-Json-Schema) · [Русский](RU-CSharp-Using-System-Text-Json-Schema) · [English](EN-CSharp-Using-System-Text-Json-Schema) · [Deutsch](DE-CSharp-Using-System-Text-Json-Schema) · [Français](FR-CSharp-Using-System-Text-Json-Schema) · [Italiano](IT-CSharp-Using-System-Text-Json-Schema) · [Español](ES-CSharp-Using-System-Text-Json-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Schema) · [日本語](JA-CSharp-Using-System-Text-Json-Schema) · [한국어](KO-CSharp-Using-System-Text-Json-Schema)

# `using System.Text.Json.Schema;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Exporte un schéma JSON qui décrit un contrat de sérialisation .NET.

Type représentatif `JsonSchemaExporter`.

## Quand l’utiliser

Utilisez `JsonSchemaExporter` pour documenter ou valider la forme JSON d’un type selon les options actuelles du sérialiseur.

## Disponibilité dans le moteur

- Directive explicite `using System.Text.Json.Schema;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Text.Json.dll`

## Exemple court · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

## Rubriques associées

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
