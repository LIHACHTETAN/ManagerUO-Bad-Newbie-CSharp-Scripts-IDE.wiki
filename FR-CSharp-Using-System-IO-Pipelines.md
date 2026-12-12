[Українська](CSharp-Using-System-IO-Pipelines) · [Русский](RU-CSharp-Using-System-IO-Pipelines) · [English](EN-CSharp-Using-System-IO-Pipelines) · [Deutsch](DE-CSharp-Using-System-IO-Pipelines) · [Français](FR-CSharp-Using-System-IO-Pipelines) · [Italiano](IT-CSharp-Using-System-IO-Pipelines) · [Español](ES-CSharp-Using-System-IO-Pipelines) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipelines) · [日本語](JA-CSharp-Using-System-IO-Pipelines) · [한국어](KO-CSharp-Using-System-IO-Pipelines)

# `using System.IO.Pipelines;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Relie les producteurs et les consommateurs de séquences d’octets mises en mémoire tampon.

Type représentatif `Pipe`.

## Quand l’utiliser

Utilisez `Pipe` quand un composant produit des blocs d’octets qu’un autre analyse progressivement, puis marquez les octets consommés avec `AdvanceTo`.

## Disponibilité dans le moteur

- Directive explicite `using System.IO.Pipelines;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.Pipelines.dll`

## Exemple court · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

## Rubriques associées

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
