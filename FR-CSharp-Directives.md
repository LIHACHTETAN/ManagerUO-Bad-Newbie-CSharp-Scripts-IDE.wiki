[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Directives, version linguistique et options de compilation

Le compilateur Roslyn 5.9 fourni résout `LanguageVersion.Latest` en C# 14 pour les fichiers `.cs` et `.csx` individuels dans le moteur. Pour les fichiers `.csproj`, le moteur utilise la valeur de `LangVersion` évaluée par le SDK pour le projet. La commande `dotnet run --file` traite les directives `#:` des applications basées sur un fichier. [Fonctionnalités de C# 14](FR-CSharp-14-Examples) · [Options du compilateur](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

Les directives commencent par `#` en début de ligne : `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Ils contrôlent la compilation ou le diagnostic. `#region` organise l'éditeur, mais ne crée pas de portée.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Résultat:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

```csharp
#nullable enable
string? name = null;
UO.Print(name ?? "unknown");
```

```csharp
#if DEBUG
UO.Print("Debug configuration");
#else
UO.Print("Regular configuration");
#endif
```

Un projet typique définit `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` et d'autres propriétés dans `.csproj`. La syntaxe est déterminée par le compilateur, et le API disponible est également déterminé par la plate-forme cible et les dépendances.

Parmi les fonctionnalités modernes de C#, les chaînes brutes, les expressions de collection, les constructeurs principaux, les modèles de liste, `required`, les capacités de référence avancées, les extensions et les propriétés avec `field` sont importantes. Pour connaître les termes exacts d'une version particulière, utilisez l'histoire officielle de la langue ; les capacités de prévisualisation sont activées par un paramètre de projet distinct.

Documentation officielle : [Directives, version linguistique et options de compilation - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
