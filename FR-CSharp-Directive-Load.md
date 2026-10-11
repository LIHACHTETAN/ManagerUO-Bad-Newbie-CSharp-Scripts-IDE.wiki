[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# Connexion des sorties .csx

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

La directive de script charge un autre fichier .csx. Pour un projet standard, utilisez Compile ou ProjectReference.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.csx)

Enregistrez cet exemple séparément dans `Example.csx`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

Résultat:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
#load "helper.csx"
```

## Une fonction auxiliaire distincte

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

Fichier `helper.csx` :

```csharp
int Double(int value) => value * 2;
```

## Fichier de configuration

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

Fichier `settings.csx` :

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
