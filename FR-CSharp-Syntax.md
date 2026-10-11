[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# Syntaxe, commentaires et noms

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

Les noms sont sensibles à la casse : `value` et `Value` sont des identifiants différents. Le mot-clé peut être utilisé comme nom avec `@`, par exemple `@event`. Les espaces séparent généralement les jetons et `{ }` définit un bloc. Les commentaires `//` continuent jusqu'à la fin de la ligne, `/* */` s'étendent sur plusieurs lignes.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

Résultat:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

Les littéraux spécifient des nombres, des chaînes, des caractères, `true`, `false` et `null`. Unicode est acceptable dans les chaînes et les noms. Ne confondez pas le caractère `'A'` avec la chaîne `"A"`.

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

Documentation officielle : [Syntaxe, commentaires et noms - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/).

