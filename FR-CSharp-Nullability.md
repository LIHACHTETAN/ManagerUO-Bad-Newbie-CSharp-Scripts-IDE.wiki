[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, types et vérifications nullables

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`T?` pour un type valeur n'autorise aucune valeur, par exemple `int?`. Les annotations nullables sur les types référence aident le compilateur à trouver des références potentielles à `null` ; ils n'ajoutent pas de vérification automatique de l'exécution. `?.` effectue un accès conditionnel, `??` spécifie le remplacement, `??=` attribue sous `null`.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Résultat:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

L'opérateur `!` supprime l'avertissement d'analyse null, mais n'empêche pas l'exception. Pour un type de valeur nullable, cochez `HasValue`, utilisez un caractère générique ou `GetValueOrDefault`. Un objet manquant et un zéro numérique sont des états différents.

Documentation officielle : [null, types et contrôles nullables - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

