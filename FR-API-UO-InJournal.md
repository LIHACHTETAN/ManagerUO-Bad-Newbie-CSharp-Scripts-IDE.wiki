[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Recherche un message dans le journal local et enregistre l'enregistrement trouvé avec ses champs.

## Paramètres

- `pattern` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `Convert.ToString` — La sous-chaîne recherchée ou plusieurs alternatives via |, par exemple success|failed. Les espaces aux bords de chaque alternative sont supprimés, les alternatives vides sont ignorées. Il s'agit d'un texte brut, pas d'une expression régulière. Utilisez un modèle non vide.
- `maxLinesOrIgnoreCase` — Uniquement sous la forme de deux arguments : -1 — l'intégralité du journal disponible, non sensible à la casse ; 0 - ne cochez aucune ligne ; nombre positif - ne vérifiez pas plus que ce nombre de dernières lignes, sensible à la casse. Les autres valeurs négatives sont limitées à 0.
- `serial` — Le troisième argument et les suivants incluent la forme étendue. Le deuxième argument de ce formulaire est le numérique serial de l'auteur du message, et non graphic/type. -1 désactive le filtre ; 0 sélectionne serial=0. Une chaîne hexadécimale contenant un nombre est également convertie en nombre ; le nom d'alias d'objet n'est pas autorisé ici.
- `color` — Le troisième argument de la forme étendue est numérique UO hue ; -1 ou 0xFFFF désactive le filtre. 0 sélectionne hue=0. Ce n'est pas RGB.
- `startTime` — Étiquette de démarrage facultative Now(), int en millisecondes. Étant donné un endTime positif, la valeur startTime=0 signifie le début de l'exécution. Si les deux marques sont manquantes/non positives, il n'y a pas de filtre temporel.
- `endTime` — Étiquette de fin facultative Now(), int en millisecondes. Absent ou 0 - heure actuelle. L’ordre des frontières positives n’est pas significatif. Le futur label est limité à l'heure actuelle.
- `newestOnly` - Facultatif bool, par défaut false. true arrête la recherche après la première correspondance ; LineCount puis 0 ou 1. false compte toutes les lignes correspondantes, en choisissant toujours la plus récente.
- `caseSensitive` — Forme étendue bool facultative, par défaut false. true est sensible à la casse. En revanche, un formulaire composé uniquement de modèles est toujours sensible à la casse.

## Valeur de retour
int : 0 – il n'y a pas de ligne appropriée ; un nombre positif est la position de l'entrée correspondante la plus récente, en comptant à partir de la fin de l'ensemble du journal, en commençant par 1. Il ne s'agit pas du nombre de correspondances ni du numéro alternatif du modèle. Pour l'index zéro, utilisez LineIndex/GetFoundedTextIndex, pour le nombre de correspondances, utilisez LineCount, pour le numéro alternatif, utilisez GetFoundedTextID. Les nouveaux messages ultérieurs peuvent modifier l'index, mais les champs enregistrés de l'enregistrement sélectionné restent disponibles.

## Comportement

- Recherche et Journal/GetJournal/LastJournalMessage enregistrent le texte et les champs d'une seule entrée dans le script actuel. Les nouveaux messages ne remplacent pas ces champs. Si un enregistrement est expulsé d'un journal limité, les champs conservés restent, mais LineIndex/GetFoundedTextIndex renvoie -1. La recherche ou la lecture suivante sélectionne une autre entrée ; une recherche infructueuse, un index invalide et un effacement via ce script réinitialisent la sélection.
- La recherche n'attend pas de nouveau texte. Le modèle vide dans le InJournal actuel correspond à n'importe quelle chaîne, mais ne donne pas d'alternative à ID ; pour vérifier les chaînes, utilisez HighJournal/LowJournal.
- La forme à deux arguments spécifie la limite/le cas, pas serial. Pour serial il est obligatoire de transmettre également la couleur. Un SetJournalLine à un seul argument peut limiter la zone de recherche.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() fournit l'hôte de l'exécution en cours : il s'agit d'un nombre entier de millisecondes de la même horloge native que celle utilisée par le journal. Ne le remplacez pas par Environment.TickCount, l'heure Unix, ou votre propre Chronomètre : l'origine sera différente. Dans un programme .cs/.csproj normal, appelez context.Now() sur les CSharpScriptGlobals passés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier le message en respectant la casse - script direct

**Paramètres et déroulement de l’exécution :**

- pattern=Vous voyez, c'est une sous-chaîne, la casse est importante. found=0 signifie absent.
- Le texte est copié à partir de l'entrée trouvée ; l'arrivée d'un nouveau message ne le remplace pas.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Les sélections multiples ne sont pas sensibles à la casse - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le deuxième argument -1 supprime la limite de ligne et désactive le respect de la casse.
- result=0 pour le succès, 1 pour l'échec ; c'est le numéro de l'alternative, pas le ID du locuteur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifiez seulement les vingt dernières lignes - classe de script

**Paramètres et déroulement de l’exécution :**

- 20 - nombre maximum de lignes à vérifier, la casse est importante. matches - le nombre de lignes correspondantes dans la zone cochée.
- trouvé contient la position plus 1, pas de correspondances. L'écriture d'un texte de diagnostic peut également être ajoutée au journal.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. Toutes les options avancées - script direct

**Paramètres et déroulement de l’exécution :**

- serial=0x00001234 — exemple de l'auteur, color=0x0044 — hue. Remplacez par de vraies valeurs. démarré/endTime — marques en millisecondes.
- true arrête la recherche à la première ligne ; false n'est pas sensible à la casse. En attendant 350 ms séparément, InJournal ne s'attend pas.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Filtrer par heure uniquement - fonction de script

**Paramètres et déroulement de l’exécution :**

- serial=-1 et color=-1 désactivent les deux filtres. Deux marqueurs limitent le temps.
- newestOnly et caseSensitive sont omis : false et false. Sans correspondance, 0 est renvoyé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
