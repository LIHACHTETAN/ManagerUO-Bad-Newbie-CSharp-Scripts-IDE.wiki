[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

Modifie le texte d'une ligne ; un formulaire distinct à un argument spécifie la limite inférieure de la recherche.

## Paramètres

- `index` — Pour le formulaire (index, texte) : index actuel de 0, où 0 est une nouvelle ligne. Pour le formulaire (index) : le nombre d'anciennes lignes à sauter depuis le début du buffer interne, pas l'index du Journal ; 0 supprime la restriction. La limite négative à un argument est limitée à 0.
- `StringIndex` — Nom de l'index dans la journalisation compatible à deux arguments : l'index actuel du Journal de 0.
- `text` — Nouveau texte d'une ligne existante, y compris une ligne vide. Obligatoire dans le formulaire de remplacement de texte.
- `Text` — Même valeur de texte dans l'enregistrement compatible.

## Valeur de retour

void - aucune valeur de retour. Si l'index n'est pas valide, la forme à deux arguments ne change rien. La forme à un argument ne modifie pas le texte.

## Comportement

- Le remplacement est local, rien n'est envoyé au serveur. Les champs auteur/heure sont conservés. Un instantané de texte déjà sélectionné reste le même jusqu'à ce que Journal ou que la recherche soit répétée.
- La limite à un argument est une extension obsolète : le nombre d'anciennes lignes dans le tampon actuel ; lorsque les enregistrements sont évincés/supprimés, sa signification change. Pour une limite fiable entre les actions, utilisez InJournalBetweenTimes avec Now().

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Marquer la dernière ligne - script direct

**Paramètres et déroulement de l’exécution :**

- 0 — nouvelle ligne ; le deuxième argument est son nouveau texte intégral.
- Cela modifie le tampon local. Entre la lecture et l’écriture, de nouveaux messages peuvent arriver ; l'indice n'est pas constant ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Remplacer le texte par une chaîne vide - fonction de script

**Paramètres et déroulement de l’exécution :**

- Une ligne vide remplace le texte, mais ne supprime pas l'entrée ni son auteur.
- L'index invalide est ignoré. existe peut être true même avec text="".

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. Supprimer la restriction de recherche - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un argument 0 signifie ne pas sauter les anciennes lignes ; c'est une autre forme de commandement.
- Recherche sans restrictions et insensible à la casse. Aucun texte n'est remplacé par ce formulaire.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
