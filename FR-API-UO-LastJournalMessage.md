[Українська](API-UO-LastJournalMessage) · [Русский](RU-API-UO-LastJournalMessage) · [English](EN-API-UO-LastJournalMessage) · [Deutsch](DE-API-UO-LastJournalMessage) · [Français](FR-API-UO-LastJournalMessage) · [Italiano](IT-API-UO-LastJournalMessage) · [Español](ES-API-UO-LastJournalMessage) · [繁體中文](ZH-TW-API-UO-LastJournalMessage) · [日本語](JA-API-UO-LastJournalMessage) · [한국어](KO-API-UO-LastJournalMessage)

# UO.LastJournalMessage

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.LastJournalMessage();
```

Lit le texte de la dernière entrée du journal local.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

string — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.

## Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Met à jour la sélection et les champs Ligne* de la même manière que Journal(0).

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire et enregistrer du texte - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; text copie la dernière ligne actuelle.
- L'impression après lecture peut elle-même devenir le dernier message.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

### 2. Vérifier la sous-chaîne - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindText renvoie la position de 1 ou 0. Seule la dernière ligne est vérifiée.
- Pour rechercher dans l'intégralité du journal, utilisez InJournal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Comparer avec le résultat de la recherche - classe de script

**Paramètres et déroulement de l’exécution :**

- correspondant est enregistré jusqu'à ce que le dernier soit lu, il ne change donc pas avec une nouvelle sélection.
- Le dernier message peut être différent de celui trouvé ; trouvé > 0 signifie une recherche réussie.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
