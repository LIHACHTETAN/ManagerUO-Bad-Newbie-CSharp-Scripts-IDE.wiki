[Українська](CSharp-Using-System-Diagnostics-Tracing) · [Русский](RU-CSharp-Using-System-Diagnostics-Tracing) · [English](EN-CSharp-Using-System-Diagnostics-Tracing) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Tracing) · [Français](FR-CSharp-Using-System-Diagnostics-Tracing) · [Italiano](IT-CSharp-Using-System-Diagnostics-Tracing) · [Español](ES-CSharp-Using-System-Diagnostics-Tracing) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Tracing) · [日本語](JA-CSharp-Using-System-Diagnostics-Tracing) · [한국어](KO-CSharp-Using-System-Diagnostics-Tracing)

# `using System.Diagnostics.Tracing;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Publication d’événements structurés, écouteurs et types de charge utile.

Type représentatif `EventSource`.

## Quand l’utiliser

Émettez un événement nommé pour le diagnostic local lorsqu’un écouteur est actif.

## Disponibilité dans le moteur

- Directive explicite `using System.Diagnostics.Tracing;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`
