[Українська](CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Русский](RU-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [English](EN-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Français](FR-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Italiano](IT-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Español](ES-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [日本語](JA-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [한국어](KO-CSharp-Using-Microsoft-CSharp-RuntimeBinder)

# `using Microsoft.CSharp.RuntimeBinder;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Liaison des opérations dynamiques de C# à l’exécution.

Type représentatif `RuntimeBinderException`.

## Quand l’utiliser

Interceptez RuntimeBinderException lorsqu’un membre attendu est absent.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.CSharp.RuntimeBinder;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `Microsoft.CSharp.dll`

## Exemple court · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

## Rubriques associées

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`
