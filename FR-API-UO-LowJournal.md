[Українська](API-UO-LowJournal) · [Русский](RU-API-UO-LowJournal) · [English](EN-API-UO-LowJournal) · [Deutsch](DE-API-UO-LowJournal) · [Français](FR-API-UO-LowJournal) · [Italiano](IT-API-UO-LowJournal) · [Español](ES-API-UO-LowJournal) · [繁體中文](ZH-TW-API-UO-LowJournal) · [日本語](JA-API-UO-LowJournal) · [한국어](KO-API-UO-LowJournal)

# UO.LowJournal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.LowJournal();
```

Renvoie l'index de journal minimum disponible.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour
int : -1 lorsque le magasin est vide ; sinon, 0 est l'index du dernier enregistrement disponible. Journal/GetJournal utilise des index zéro du nouvel enregistrement à l'ancien ; un résultat positif InJournal utilise un compte unique différent.

## Comportement

- Les nouveaux messages et le nettoyage changent les limites. L'ordre ici est Journal(0) de la nouvelle entrée à l'ancienne entrée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier les entrées - script direct

**Paramètres et déroulement de l’exécution :**

- Une limite négative signifie un tampon vide.
- Si le tampon n'est pas vide, Journal(0) lit une nouvelle entrée.

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lire la ligne à la limite - fonction de script

**Paramètres et déroulement de l’exécution :**

- L'index est transmis directement au Journal, sans en soustraire un.
- L'index peut changer avec les messages entrants ; Le tampon n'est pas gelé entre les appels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lire la plage de journaux actuelle - Classe de script

**Paramètres et déroulement de l’exécution :**

- LowJournal et HighJournal forment les frontières des indices. Ce n'est pas le nombre de lignes ; le contenu du journal peut changer entre les appels.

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
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```
