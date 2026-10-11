[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

Attend un message approprié avec le nom de l'auteur du système.

## Paramètres

- `StartTime` - Étiquette de début requise : int Now() en millisecondes, 0 - début de l'exécution. La double date OLE de LineTime (dates modernes 20000…100000 jours) est également acceptée. Les 20000…100000 entiers sont toujours des millisecondes, pas une date. Ne communiquez pas l’âge de l’entrée.
- `Convert.ToString` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide. Recherche insensible à la casse.
- `MaxWaitTimeMS` — Délai d'expiration int obligatoire en millisecondes ; une valeur positive limite l'attente, 0 signifie attendre sans limite. Les valeurs négatives sont limitées à 0. L'arrêt du script interrompt l'attente.

## Valeur de retour

bool - true si le texte est trouvé, false s'il y a un timeout positif sans correspondance. Ce n'est pas un indice ou une quantité. Les valeurs booléennes peuvent également être affichées sous la forme 1/0 dans le script.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La limite initiale est fixée lors de l'appel, l'interrogation a lieu environ toutes les 25 ms. L'anticipation elle-même ne déclenche pas la compétence ou l'objet. LineCount après attente fait référence à la dernière recherche.
- Dans cette adaptation, System est identifié par le nom de l'auteur, sans tenir compte de la casse ; L'équipe travaille avec la revue généraliste ClassicUO.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. En attente d'une étiquette enregistrée - script direct

**Paramètres et déroulement de l’exécution :**

- commencé - la limite avant d'attendre. 3000 — attente maximale en millisecondes. Le modèle contient deux résultats.
- false — le texte n'a pas été trouvé pendant cette période ; le serveur aurait pu utiliser une formulation différente.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Vérification brève dès le début de l'exécution - fonction script

**Paramètres et déroulement de l’exécution :**

- 0 - démarrage du runtime, sans désactivation du délai d'attente. 100 - délai d'attente.
- La ligne trouvée se trouve peut-être déjà dans le journal avant l'appel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Limite de calendrier de la ligne sélectionnée - Classe de script

**Paramètres et déroulement de l’exécution :**

- le tampon enregistre double LineTime sans Convert.ToInt32/Convert.ToString : il s'agit d'une date du calendrier, pas de Now(). 1500 — millisecondes à attendre.
- La frontière est activée. La chaîne sélectionnée elle-même peut convenir si elle contient une réponse.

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
