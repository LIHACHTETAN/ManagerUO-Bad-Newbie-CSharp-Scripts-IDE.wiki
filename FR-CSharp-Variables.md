[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# Variables, constantes et portée

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

Une variable doit être déclarée avant d'être utilisée et recevoir une valeur avant d'être lue. Le nom local est visible dans son bloc ; paramètre - à l'intérieur de la méthode. `const` spécifie une valeur au moment de la compilation, `readonly` limite l'affectation du champ à un constructeur ou à une déclaration.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

Dans un script, les variables régulières et les instances de classe individuelles sont préférées. Les champs statiques appartiennent au type, le script compilé mis en cache peut donc les conserver entre les exécutions. N'utilisez pas `static` pour des données de caractères spécifiques.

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
