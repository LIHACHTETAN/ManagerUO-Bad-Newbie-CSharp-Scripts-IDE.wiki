[Українська](CSharp-Using-System-Runtime-InteropServices-Java) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Java) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Java) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Java) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Java) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Java) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Java) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Java) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Java) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Java)

# `using System.Runtime.InteropServices.Java;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit l’infrastructure du CLR pour les échanges avec l’environnement d’exécution Java.

Type représentatif `JavaMarshal`.

## Quand l’utiliser

Consultez `JavaMarshal` si un adaptateur doit transférer des valeurs entre .NET et Java sur un environnement doté de cette passerelle.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.Java;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
