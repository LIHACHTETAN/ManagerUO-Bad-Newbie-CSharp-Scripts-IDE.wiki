[Українська](CSharp-Conditions) · [Русский](RU-CSharp-Conditions) · [English](EN-CSharp-Conditions) · [Deutsch](DE-CSharp-Conditions) · [Français](FR-CSharp-Conditions) · [Italiano](IT-CSharp-Conditions) · [Español](ES-CSharp-Conditions) · [繁體中文](ZH-TW-CSharp-Conditions) · [日本語](JA-CSharp-Conditions) · [한국어](KO-CSharp-Conditions)

# Conditions et changement

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`if` accepte `bool`. Vérifier le résultat numérique de l'équipe qui joue par une comparaison explicite selon son contrat, par exemple `result != 0` ; Ne considérez pas un zéro comme une erreur sans description de la commande.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

Résultat:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

```csharp
int hp = UO.GetHP();
if (hp > 50)
{
    UO.Print("High HP");
}
else if (hp > 0)
{
    UO.Print("HP is available");
}
else
{
    UO.Print("Check character state");
}
```

L'opérateur `switch` sélectionne la branche avec `case`, `when` et `default`. L'expression `switch` renvoie une valeur. Les branches peuvent utiliser des modèles de type, de propriété et de plage.

```csharp
int distance = 3;
string label = distance switch
{
    0 => "here",
    <= 2 => "near",
    < 10 => "reachable area",
    _ => "far"
};
UO.Print(label);
```

Documentation officielle : [Conditions et changement - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements).

