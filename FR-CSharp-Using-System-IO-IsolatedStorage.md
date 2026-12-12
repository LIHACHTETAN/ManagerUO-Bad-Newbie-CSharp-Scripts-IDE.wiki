[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Organise le stockage de l’application par périmètre d’isolation.

Type représentatif `IsolatedStorageFile`.

## Quand l’utiliser

Utilisez `IsolatedStorageScope` dans le code de compatibilité qui conserve un espace de stockage de fichiers distinct par utilisateur ou par assembly.

## Disponibilité dans le moteur

- Directive explicite `using System.IO.IsolatedStorage;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.IsolatedStorage.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.IsolatedStorage.dll`

## Exemple court · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## Rubriques associées

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
