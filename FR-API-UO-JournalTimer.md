[Українська](API-UO-JournalTimer) · [Русский](RU-API-UO-JournalTimer) · [English](EN-API-UO-JournalTimer) · [Deutsch](DE-API-UO-JournalTimer) · [Français](FR-API-UO-JournalTimer) · [Italiano](IT-API-UO-JournalTimer) · [Español](ES-API-UO-JournalTimer) · [繁體中文](ZH-TW-API-UO-JournalTimer) · [日本語](JA-API-UO-JournalTimer) · [한국어](KO-API-UO-JournalTimer)

# UO.JournalTimer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.JournalTimer(object? arg0);
```

Lit le champ d'horodatage d'une ligne à l'index actuel sans modifier l'entrée sélectionnée.

## Paramètres

- `index` - Obligatoire int - index actuel : 0 signifie la ligne la plus récente, 1 - la précédente. Les index sont décalés lorsque les messages arrivent. Ce n'est pas une variante serial, ni une variante ID du modèle, ni un résultat positif de InJournal.

## Valeur de retour

int — étiquette d'enregistrement en millisecondes à partir du début de l'exécution, compatible avec Now(). 0 pour l'enregistrement avant l'exécution ; -1 pour un index/heure invalide. Ce n'est pas l'âge du record ni les dixièmes de seconde UO.Timer().

## Comportement

- Chaque appel lit la position actuelle. Pour un texte et des champs cohérents du même enregistrement, d'abord Journal(index), puis GetFoundedText/Line*. Les valeurs nulles peuvent être des données réelles.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Nouveau champ d'enregistrement - script direct

**Paramètres et déroulement de l’exécution :**

- 0 est l'index de la nouvelle ligne. La présence d'un tampon est vérifiée.
- int — étiquette d'enregistrement en millisecondes à partir du début de l'exécution, compatible avec Now(). 0 pour l'enregistrement avant l'exécution ; -1 pour un index/heure invalide. Ce n'est pas l'âge du record ni les dixièmes de seconde UO.Timer().

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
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
        var value = UO.JournalTimer(1);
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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
