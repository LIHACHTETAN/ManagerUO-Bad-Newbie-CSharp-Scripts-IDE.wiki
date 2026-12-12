[Українська](CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Marshalling)

# `using System.Runtime.InteropServices.Marshalling;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Configure la façon dont le code d’interopérabilité généré convertit les données entre code managé et natif.

Type représentatif `MarshalUsingAttribute`.

## Quand l’utiliser

Utilisez `MarshalUsingAttribute` pour convertir explicitement un paramètre natif, par exemple une chaîne .NET en UTF-8.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.InteropServices.Marshalling;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
