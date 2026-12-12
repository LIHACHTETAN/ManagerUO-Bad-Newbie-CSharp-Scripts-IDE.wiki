[Українська](CSharp-Using-System-Reflection-Emit) · [Русский](RU-CSharp-Using-System-Reflection-Emit) · [English](EN-CSharp-Using-System-Reflection-Emit) · [Deutsch](DE-CSharp-Using-System-Reflection-Emit) · [Français](FR-CSharp-Using-System-Reflection-Emit) · [Italiano](IT-CSharp-Using-System-Reflection-Emit) · [Español](ES-CSharp-Using-System-Reflection-Emit) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Emit) · [日本語](JA-CSharp-Using-System-Reflection-Emit) · [한국어](KO-CSharp-Using-System-Reflection-Emit)

# `using System.Reflection.Emit;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Crée des méthodes à l’exécution et émet de l’IL pour le code généré.

Type représentatif `DynamicMethod`.

## Quand l’utiliser

Dans un environnement compatible avec le code dynamique, créez un petit délégué IL à appeler plusieurs fois avec `DynamicMethod`.

## Disponibilité dans le moteur

- Directive explicite `using System.Reflection.Emit;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

## Exemple court · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

## Rubriques associées

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
