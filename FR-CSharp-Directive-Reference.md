[Українська](CSharp-Directive-Reference) · [Русский](RU-CSharp-Directive-Reference) · [English](EN-CSharp-Directive-Reference) · [Deutsch](DE-CSharp-Directive-Reference) · [Français](FR-CSharp-Directive-Reference) · [Italiano](IT-CSharp-Directive-Reference) · [Español](ES-CSharp-Directive-Reference) · [繁體中文](ZH-TW-CSharp-Directive-Reference) · [日本語](JA-CSharp-Directive-Reference) · [한국어](KO-CSharp-Directive-Reference)

# Connexion de l'assemblage à .csx

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

La directive script ajoute un assembly géré prêt à l'emploi pour la compilation de scripts. La bibliothèque doit exister dans le chemin spécifié.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.csx)

Enregistrez cet exemple séparément dans `Example.csx`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.csx`:

```csharp
#r "Library.dll"
UO.Print(Demo.Number.Value.ToString());
```

`Library.cs`:

```csharp
// PROJECT-EXAMPLE
namespace Demo; public static class Number { public static int Value => 7; }
```

`Library.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework><EnableDefaultCompileItems>false</EnableDefaultCompileItems></PropertyGroup><ItemGroup><Compile Include="Library.cs" /></ItemGroup></Project>
```

```powershell
dotnet build Library.csproj -o .
```

Résultat:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
#r "path/Library.dll"
```

Tout d'abord, enregistrez les fichiers de bibliothèque répertoriés et exécutez une version dotnet pour ceux-ci .csproj. #r chemins sont donnés pour Debug/net10.0. Pour NuGet ou un ensemble de dépendances, il est plus pratique d'utiliser immédiatement le scénario .csproj avec PackageReference.

## Bibliothèque de fonctions mathématiques

```csharp
#r "ApiLibrary/bin/Debug/net10.0/ApiLibrary.dll"
UO.Print(Demo.Tools.Double(4).ToString());
```

Fichier `ApiLibrary/ApiLibrary.csproj` :

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Fichier `ApiLibrary/Tools.cs` :

```csharp
namespace Demo; public static class Tools { public static int Double(int value) => value * 2; }
```

## Bibliothèque de propres modèles

```csharp
#r "Models/bin/Debug/net10.0/Models.dll"
Demo.Point point = new(2, 3);
UO.Print((point.X + point.Y).ToString());
```

Fichier `Models/Models.csproj` :

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Fichier `Models/Point.cs` :

```csharp
namespace Demo; public readonly record struct Point(int X, int Y);
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
