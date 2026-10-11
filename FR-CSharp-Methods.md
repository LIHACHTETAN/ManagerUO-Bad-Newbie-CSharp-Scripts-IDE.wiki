[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# Méthodes, paramètres et fonctions locales

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

La méthode déclare le type de résultat, le nom et les paramètres. `void` signifie aucun résultat ; d'autres méthodes renvoient une valeur via `return`. Les surcharges diffèrent par leurs paramètres. Les paramètres nommés et facultatifs font référence à la déclaration de méthode spécifique.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

Résultat:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
string MakeMessage(string name, int count = 1)
{
    return $"{name}: {count}";
}
UO.Print(MakeMessage(name: "Items", count: 3));
UO.Print(MakeMessage("Attempt"));
```

```csharp
int Total(params int[] numbers) => numbers.Sum();
int value = Total(2, 3, 4);
UO.Print(value.ToString());
```

Les paramètres réguliers transmettent la valeur d'une variable ; Pour une référence à un objet, la référence elle-même est copiée. `ref` permet de lire et de modifier la variable du code appelant, `out` nécessite d'attribuer une valeur de sortie, `in` passe un argument via un lien en lecture seule. Renvoyer un résultat, appeler une méthode et la déclarer sont des actions différentes.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

Documentation officielle : [Méthodes, paramètres et fonctions locales - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

