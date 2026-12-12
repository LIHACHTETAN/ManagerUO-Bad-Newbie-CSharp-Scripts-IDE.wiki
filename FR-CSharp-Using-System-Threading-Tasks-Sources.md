[Українська](CSharp-Using-System-Threading-Tasks-Sources) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Sources) · [English](EN-CSharp-Using-System-Threading-Tasks-Sources) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Sources) · [Français](FR-CSharp-Using-System-Threading-Tasks-Sources) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Sources) · [Español](ES-CSharp-Using-System-Threading-Tasks-Sources) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Sources) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Sources) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Sources)

# `using System.Threading.Tasks.Sources;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient des sources de bas niveau pour fournir les résultats de ValueTask et planifier leur traitement.

Type représentatif `ManualResetValueTaskSourceCore<int>`.

## Quand l’utiliser

Dans une source `ValueTask` réutilisable, incluez `Version` dans le jeton et appelez `Reset` après lecture du résultat.

## Disponibilité dans le moteur

- Directive explicite `using System.Threading.Tasks.Sources;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

## Rubriques associées

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
