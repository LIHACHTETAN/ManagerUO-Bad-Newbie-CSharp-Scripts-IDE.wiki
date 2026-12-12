[Українська](CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [English](EN-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-JavaScript)

# `using System.Runtime.InteropServices.JavaScript;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Relie .NET et JavaScript dans les navigateurs ou les environnements WebAssembly pris en charge.

Type représentatif `JSImportAttribute`.

## Quand l’utiliser

Ajoutez `JSImport` à la déclaration partielle correspondante pour appeler une fonction d’un module JavaScript importé depuis une application .NET dans le navigateur.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.JavaScript;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Runtime.InteropServices.JavaScript.dll`

## Exemple court · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
