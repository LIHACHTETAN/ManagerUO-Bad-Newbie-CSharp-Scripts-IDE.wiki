[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

Recherche une chaîne entre deux horodatages d'exécution et stocke l'entrée correspondante la plus récente.

## Paramètres

- `pattern` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `text` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `startTime` — Étiquette obligatoire Now() : int millisecondes à partir du début de l'exécution. 0 - début de l'exécution. Il ne s'agit pas de l'âge du dossier ni de la date fractionnaire LineTime.
- `endTime` — Étiquette de fin facultative Now(). En cas d'omission ou de non-positif, l'heure actuelle est utilisée. Les limites positives peuvent être transmises dans l’ordre inverse ; la limite future est limitée à l'heure actuelle.
- `limit` - Quatrième argument facultatif : -1 - aucune limite et insensible à la casse ; nombre positif : nombre maximum de lignes dans l'intervalle, sensible à la casse ; 0 et valeurs négatives sauf -1 - ne vérifient pas les chaînes.
- `maxLinesOrIgnoreCase` — Un autre nom pour le quatrième argument à limiter dans l'enregistrement compatible : -1 désactive la limite et la sensibilité à la casse, sinon limite de lignes non négative.

## Valeur de retour
int : 0 – il n'y a pas de ligne appropriée ; un nombre positif est la position de l'entrée correspondante la plus récente, en comptant à partir de la fin de l'ensemble du journal, en commençant par 1. Il ne s'agit pas du nombre de correspondances ni du numéro alternatif du modèle. Pour l'index zéro, utilisez LineIndex/GetFoundedTextIndex, pour le nombre de correspondances, utilisez LineCount, pour le numéro alternatif, utilisez GetFoundedTextID. Les nouveaux messages ultérieurs peuvent modifier l'index, mais les champs enregistrés de l'enregistrement sélectionné restent disponibles.

## Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- Les formulaires avec deux ou trois arguments sont sensibles à la casse. Les bordures sont incluses. Le calcul de l'intervalle ne met pas le script en pause.
- Ici, transmettez des étiquettes entières à Now(). LineTime renvoie une autre unité. Répertoire principal : .

Now() fournit l'hôte de l'exécution en cours : il s'agit d'un nombre entier de millisecondes de la même horloge native que celle utilisée par le journal. Ne le remplacez pas par Environment.TickCount, l'heure Unix, ou votre propre Chronomètre : l'origine sera différente. Dans un programme .cs/.csproj normal, appelez context.Now() sur les CSharpScriptGlobals passés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier les messages après l'action - script direct

**Paramètres et déroulement de l’exécution :**

- démarré est enregistré jusqu'à UseSkill. endTime omis - jusqu'à l'heure actuelle ; Hidden est un exemple de texte côté serveur.
- Le cas est pris en compte. Le message ne prouve pas l'état actuel ; UO.Hidden() lit l'état du personnage.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Intervalle fixe depuis le démarrage - fonction de script

**Paramètres et déroulement de l’exécution :**

- startTime=0 — début de l'exécution ; terminé - étiquette de fin enregistrée en millisecondes.
- Les nouveaux messages après la fin ne sont pas inclus. Les anciens enregistrements avant l'exécution sont également en dehors de l'intervalle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. Alternatives insensibles aux intervalles et à la casse - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le dernier -1 supprime la limite de ligne et désactive la casse. Le troisième argument est l'étiquette de fin, pas le délai.
- Résultat ID : 0 pour réussite, 1 pour échec. La vérification de trouvé > 0 est requise.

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
