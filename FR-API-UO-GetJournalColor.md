[Українська](API-UO-GetJournalColor) · [Русский](RU-API-UO-GetJournalColor) · [English](EN-API-UO-GetJournalColor) · [Deutsch](DE-API-UO-GetJournalColor) · [Français](FR-API-UO-GetJournalColor) · [Italiano](IT-API-UO-GetJournalColor) · [Español](ES-API-UO-GetJournalColor) · [繁體中文](ZH-TW-API-UO-GetJournalColor) · [日本語](JA-API-UO-GetJournalColor) · [한국어](KO-API-UO-GetJournalColor)

# UO.GetJournalColor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetJournalColor(object? arg0);
```

Lit le champ hue de la ligne à l'index actuel sans modifier l'entrée sélectionnée.

## Paramètres

- `index` - Obligatoire int - index actuel : 0 signifie la ligne la plus récente, 1 - la précédente. Les index sont décalés lorsque les messages arrivent. Ce n'est pas une variante serial, ni une variante ID du modèle, ni un résultat positif de InJournal.

## Valeur de retour

string - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

## Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, d'abord Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Nouveau champ d'enregistrement - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- string - UO hue comme 0x0044 ; si l'index 0x0000 est incorrect. Ce n'est pas RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Champ d'enregistrement précédent - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 1 est la ligne précédente, pas serial=1.
- L'entrée GetFoundedText/Ligne* sélectionnée par la recherche n'est pas modifiée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enregistrer la valeur avant la prochaine action - Classe de script

**Paramètres et déroulement de l’exécution :**

- value copie le champ au moment de l'appel. Attendre ne met pas à jour la variable.
- Pour relire la ligne actuelle 0, appelez à nouveau la commande ; il s'agit peut-être déjà d'une autre entrée.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var value = UO.GetJournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
