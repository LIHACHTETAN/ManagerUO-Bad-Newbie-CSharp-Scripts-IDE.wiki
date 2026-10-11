[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddJournalIgnore(object? arg0);
```

Ajoute un filtre de texte local pour les entrées du journal de jeu ClassicUO.

## Paramètres

- `Convert.ToString` - fragment de texte non vide à rechercher dans le texte de l'entrée de journal.

## Valeur de retour

`void`. La commande ne renvoie pas le nombre de correspondances.

## Comportement

- Le texte est coupé sur les bords ; aucune ligne vide n'est ajoutée. Lors de la vérification d'un enregistrement, la recherche d'une sous-chaîne est effectuée sans tenir compte de la casse. L'entrée correspondante est masquée localement dans le journal client ; le serveur ne reçoit pas le filtre. `UO.ClearJournalIgnore()` efface tous les filtres de texte ajoutés. Les entrées déjà affichées ne sont pas restaurées une fois effacées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Masquer les nouveaux messages contenant cette phrase. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Masquer les nouveaux messages contenant cette phrase.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. Le filtre recherche une sous-chaîne qui ne respecte pas la casse. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le filtre recherche une sous-chaîne qui ne respecte pas la casse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. Plusieurs appels ajoutent des filtres de texte indépendants. - cours de script

**Paramètres et déroulement de l’exécution :**

- Plusieurs appels ajoutent des filtres de texte indépendants.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
