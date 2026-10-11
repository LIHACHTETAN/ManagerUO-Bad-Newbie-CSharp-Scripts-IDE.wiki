[Українська](CSharp-Arrays) · [Русский](RU-CSharp-Arrays) · [English](EN-CSharp-Arrays) · [Deutsch](DE-CSharp-Arrays) · [Français](FR-CSharp-Arrays) · [Italiano](IT-CSharp-Arrays) · [Español](ES-CSharp-Arrays) · [繁體中文](ZH-TW-CSharp-Arrays) · [日本語](JA-CSharp-Arrays) · [한국어](KO-CSharp-Arrays)

# Tableaux, index et plages

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

Un tableau a une longueur fixe lors de sa création et stocke des éléments du même type. L'indice part de zéro. `Length` renvoie le nombre d'éléments. Un tableau irrégulier contient d'autres tableaux ; multidimensionnel utilise plusieurs index.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] counts = [2, 3, 4];
System.Console.WriteLine(counts[0]);
System.Console.WriteLine(counts[^1]);
```

Résultat:

```text
2
4
```

<!-- SIMPLE-CSharp-END -->

```csharp
int[] values = [10, 20, 30, 40];
int last = values[^1];
int[] middle = values[1..3];
UO.Print($"Last={last}, middle={string.Join(",", middle)}");
```

```csharp
int[,] grid = new int[2, 3];
grid[1, 2] = 7;
int[][] groups = [[1, 2], [3]];
UO.Print($"Grid={grid[1, 2]}, group={groups[0].Length}");
```

`^1` désigne le dernier élément, la plage de `start..end` n'inclut pas `end`. Pour les tableaux dont le contenu est inconnu, vérifiez d'abord la longueur, puis accédez à l'élément. La création d'une plage de tableau crée un nouveau tableau.

Documentation officielle : [Tableaux, index et plages - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/arrays).

