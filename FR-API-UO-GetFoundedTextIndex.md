[Українська](API-UO-GetFoundedTextIndex) · [Русский](RU-API-UO-GetFoundedTextIndex) · [English](EN-API-UO-GetFoundedTextIndex) · [Deutsch](DE-API-UO-GetFoundedTextIndex) · [Français](FR-API-UO-GetFoundedTextIndex) · [Italiano](IT-API-UO-GetFoundedTextIndex) · [Español](ES-API-UO-GetFoundedTextIndex) · [繁體中文](ZH-TW-API-UO-GetFoundedTextIndex) · [日本語](JA-API-UO-GetFoundedTextIndex) · [한국어](KO-API-UO-GetFoundedTextIndex)

# UO.GetFoundedTextIndex

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetFoundedTextIndex();
```

Renvoie l'index actuel de l'entrée sélectionnée, si elle est toujours stockée dans le journal.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int est l'index actuel de 0 (ligne la plus récente). -1 signifie qu'il n'y a pas de choix ou que l'entrée sélectionnée a déjà été supprimée/préemptée. Ce n'est pas le résultat de InJournal : 1 n'a pas besoin d'être soustrait de l'index.

## Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- L'index est recalculé en fonction de l'identité de l'enregistrement. Les nouveaux messages l’augmentent. L'ancien index stocké n'est pas constant ID ; pour le texte, GetFoundedText est plus sûr.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Index de l'enregistrement trouvé - script direct

**Paramètres et déroulement de l’exécution :**

- Getter sans arguments lit la sélection du script actuel. 0 — nouvelle ligne, -1 — aucune ligne dans le tampon actuel.
- Le texte est extrait de l'entrée enregistrée afin que de nouveaux messages ne le remplacent pas.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.GetFoundedTextIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Vérifier la lecture avant - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Journal(0) sélectionne la dernière entrée ; la vérification exclut un journal vide.
- Un texte vide est autorisé pour une entrée valide.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.Journal(0);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Mettre à jour l'index après avoir attendu - Classe de script

**Paramètres et déroulement de l’exécution :**

- Attendre 100 ms permet l'arrivée de nouveaux messages. après trouve à nouveau la même entrée.
- après peut augmenter ou devenir -1 une fois supprimé ; GetFoundedText contient toujours le texte enregistré.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.GetFoundedTextIndex();
            UO.Wait(100);
            var after = UO.GetFoundedTextIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
