[Українська](CSharp-Loops) · [Русский](RU-CSharp-Loops) · [English](EN-CSharp-Loops) · [Deutsch](DE-CSharp-Loops) · [Français](FR-CSharp-Loops) · [Italiano](IT-CSharp-Loops) · [Español](ES-CSharp-Loops) · [繁體中文](ZH-TW-CSharp-Loops) · [日本語](JA-CSharp-Loops) · [한국어](KO-CSharp-Loops)

# Boucles, pause, continuation et retour

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

`for` spécifie l'action initiale, la condition et le changement ; `foreach` parcourt la séquence ; `while` vérifie la condition avant l'itération ; `do` - après. `break` termine la boucle, `continue` passe à l'itération suivante, `return` quitte la méthode ou le script.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Résultat:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
for (int attempt = 1; attempt <= 3; attempt++)
{
    UO.Print($"Attempt {attempt}");
    await WaitAsync(100);
}
```

```csharp
string[] names = ["self", "backpack", "lasttarget"];
foreach (string name in names)
{
    if (name == "backpack") continue;
    UO.Print(UO.GetSerial(name));
}
```

```csharp
int left = 3;
while (left > 0)
{
    left--;
    await WaitAsync(50);
}
do
{
    UO.Print("Runs at least once");
} while (false);
```

Les scripts d'arrière-plan infinis doivent avoir une condition d'arrêt et d'attente claire lorsqu'ils attendent un état externe. `goto` existe dans le langage, mais les boucles et méthodes régulières sont généralement plus claires.

Documentation officielle : [Boucles, interruption, continuation et retour - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements).

