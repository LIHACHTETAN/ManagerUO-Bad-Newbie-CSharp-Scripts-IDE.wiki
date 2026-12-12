[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# Bibliothèques du moteur C#

[Espaces de noms C#](FR-CSharp-Using-Index)

Les scripts s’exécutent sur .NET 10. Les assemblages disponibles dépendent du processus qui demande la compilation. Le client autonome, la session en arrière-plan et l’éditeur hors ligne peuvent fournir des références différentes.

Pour les actions en jeu, utilisez l’API publique `UO.*` de `ClassicUO.CSharp.dll`. L’éditeur hors ligne peut vérifier la syntaxe et les types. Les actions en jeu nécessitent une session active. `InjectionScript.dll` contient la couche de compatibilité `InjectionScript.Runtime`.

- [Commandes de jeu `UO`](FR-Runtime-API-Alphabetical-Index)
- [Assemblages et NuGet](FR-CSharp-Libraries-NuGet)

Le moteur importe automatiquement ces espaces de noms dans les scripts `.csx`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` donne accès aux noms des assemblages déjà référencés. Pour ajouter une DLL, utilisez `#r` si l’hôte le permet ou ajoutez une référence dans le fichier `.csproj`. Une directive `using` suffit généralement pour `System.Globalization` et `System.Text.RegularExpressions`.

## Exemple avec la bibliothèque standard

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Affiche `123` dans la sortie du script.

## Assemblages internes de la distribution

`cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll` et `ClassicUO.Utility.dll` appartiennent au client et au moteur. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll` et `ClassicUO.SessionTools.dll` prennent en charge Manager, les sessions en arrière-plan et l’éditeur. Leurs types internes peuvent changer entre les versions.

## Documentation des bibliothèques

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
