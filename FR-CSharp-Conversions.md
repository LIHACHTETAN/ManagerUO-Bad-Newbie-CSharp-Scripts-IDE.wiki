[Українська](CSharp-Conversions) · [Русский](RU-CSharp-Conversions) · [English](EN-CSharp-Conversions) · [Deutsch](DE-CSharp-Conversions) · [Français](FR-CSharp-Conversions) · [Italiano](IT-CSharp-Conversions) · [Español](ES-CSharp-Conversions) · [繁體中文](ZH-TW-CSharp-Conversions) · [日本語](JA-CSharp-Conversions) · [한국어](KO-CSharp-Conversions)

# Transformations et analyse des valeurs

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

La conversion implicite est effectuée sans conversion si les types le permettent. L'explicite s'écrit `(Type)value`. La conversion d'un nombre ne remplace pas l'analyse d'une chaîne. `TryParse` vous permet de vérifier le texte sans exception, et `checked` détecte le dépassement d'entier.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count + 1);
```

Résultat:

```text
13
```

<!-- SIMPLE-CSharp-END -->

```csharp
int number = 42;
double wide = number;
int whole = (int)12.9;
if (int.TryParse("350", out int delay))
{
    await WaitAsync(delay);
}
UO.Print($"{wide}, {whole}");
```

Utilisez `is` pour la vérification de type et `as` pour la conversion de type de référence, le résultat étant `null` s'il y a une incompatibilité. Le boxing encadre le type de valeur dans `object`, le déballage nécessite un type de source approprié.

```csharp
object value = "target";
if (value is string name)
{
    UO.Print(name.ToUpperInvariant());
}
long limit = checked((long)int.MaxValue + 1);
UO.Print(limit.ToString());
```

Documentation officielle : [Conversions et analyse de valeurs - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/casting-and-type-conversions).

