[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variables, constantes et portée

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

Une variable doit être déclarée avant d'être utilisée et recevoir une valeur avant d'être lue. Le nom local est visible dans son bloc ; paramètre - à l'intérieur de la méthode. `const` spécifie une valeur au moment de la compilation, `readonly` limite l'affectation du champ à un constructeur ou à une déclaration.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
const int Limit = 10;
System.Console.WriteLine($"{count}/{Limit}");
```

Résultat:

```text
5/10
```

<!-- SIMPLE-CSharp-END -->

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

Un champ statique appartient à son type et est partagé par ses instances pendant une exécution. Chaque lancement de `.csx`, `.cs` ou `.csproj` isole les types utilisateur et leurs champs statiques ; le cache du code compilé ne conserve pas ces champs entre les lancements. Les données statiques des bibliothèques .NET et de l’hôte partagées restent communes : n’y stockez pas de données propres à un personnage.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

Documentation officielle : [Variables, constantes et portée - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).

