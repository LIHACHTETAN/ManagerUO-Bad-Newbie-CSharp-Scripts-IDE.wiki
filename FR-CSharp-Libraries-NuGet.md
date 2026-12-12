[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# Bibliothèques, projets et NuGet

[Bibliothèques du moteur C#](FR-CSharp-Engine-Libraries)

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

La bibliothèque `.dll` contient des types compilés. Un `.csproj` standard peut faire référence à un autre projet, une bibliothèque locale ou un package NuGet. `using` connecte les noms mais n'ajoute pas l'assembly manquant ; La dépendance doit être disponible pour le compilateur au démarrage.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(System.Math.Abs(-3));
```

Résultat:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```xml
<ItemGroup>
  <ProjectReference Include="../Shared/Shared.csproj" />
  <Reference Include="LocalLibrary">
    <HintPath>lib/LocalLibrary.dll</HintPath>
  </Reference>
</ItemGroup>
```

Dans un projet standard, la dépendance NuGet est déclarée comme `PackageReference` avec la version sélectionnée. `dotnet restore` restaure les packages, `dotnet build` compile le projet. Pour travailler avec `.csproj`, vous avez besoin de SDK ; l'exécution régulière et SDK résolvent différents problèmes.

Pour le script `.csx`, il existe des directives `#r` pour la référence d'assembly et `#load` pour le script source si configurées par l'hôte. La méthode de connexion pour le jeu API et le point d'entrée du projet utilisateur sont décrits séparément dans les modèles IDE. Ne créez pas de deuxième objet de session de jeu indépendant dans la bibliothèque.

Documentation officielle : [Bibliothèques, Projets et NuGet - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
