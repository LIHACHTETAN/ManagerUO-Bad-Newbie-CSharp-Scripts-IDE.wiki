[Українська](CSharp-Using-System-Threading-Tasks) · [Русский](RU-CSharp-Using-System-Threading-Tasks) · [English](EN-CSharp-Using-System-Threading-Tasks) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks) · [Français](FR-CSharp-Using-System-Threading-Tasks) · [Italiano](IT-CSharp-Using-System-Threading-Tasks) · [Español](ES-CSharp-Using-System-Threading-Tasks) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks) · [日本語](JA-CSharp-Using-System-Threading-Tasks) · [한국어](KO-CSharp-Using-System-Threading-Tasks)

# `using System.Threading.Tasks;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Représente le travail asynchrone et prend en charge l’annulation et les opérations concurrentes.

Type représentatif `Task`.

## Quand l’utiliser

Utilisez `Task.WhenAll` si des opérations asynchrones indépendantes ont démarré et que la suite exige tous leurs résultats.

## Disponibilité dans le moteur

- Importé automatiquement dans .csx `using System.Threading.Tasks;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Threading.Tasks.Parallel.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Tasks.Parallel.dll`

## Exemple court · .cs

```csharp
using System.Threading.Tasks;

System.Console.WriteLine(typeof(Task).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading.Tasks;
using System;
using System.Linq;

int[] data = await Task.WhenAll(Task.FromResult(2), Task.FromResult(3));
Console.WriteLine(data.Sum());
```

## Rubriques associées

- [Microsoft Learn · System.Threading.Tasks](https://learn.microsoft.com/dotnet/api/system.threading.tasks?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
