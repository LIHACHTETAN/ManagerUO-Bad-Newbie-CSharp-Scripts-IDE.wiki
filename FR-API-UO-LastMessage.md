[Українська](API-UO-LastMessage) · [Русский](RU-API-UO-LastMessage) · [English](EN-API-UO-LastMessage) · [Deutsch](DE-API-UO-LastMessage) · [Français](FR-API-UO-LastMessage) · [Italiano](IT-API-UO-LastMessage) · [Español](ES-API-UO-LastMessage) · [繁體中文](ZH-TW-API-UO-LastMessage) · [日本語](JA-API-UO-LastMessage) · [한국어](KO-API-UO-LastMessage)

# UO.LastMessage

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.LastMessage();
```

Lit le texte de la dernière entrée du journal local.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

string — texte de la nouvelle entrée ; chaîne vide s'il n'y a pas de journal ou si l'entrée elle-même contient du texte vide.

## Comportement

- Ce getter lit la nouvelle entrée mais conserve l'ancienne sélection GetFoundedText/Line*. Pour sélectionner la dernière entrée, utilisez LastJournalMessage ou Journal(0).
- Répertoire principal : https://forum.yoko.com.ua/viewtopic.php?p=27633.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire et enregistrer du texte - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; text copie la dernière ligne actuelle.
- L'impression après lecture peut elle-même devenir le dernier message.

```csharp
var text = UO.LastMessage();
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
    var text = UO.LastMessage();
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
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
