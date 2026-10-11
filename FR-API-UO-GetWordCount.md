[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

Compte les champs de texte non vides. Vous permet de vérifier le nombre de coordonnées avant l'analyse et de déterminer les limites d'énumération de la liste.

## Paramètres

- `value` — Chaîne source. La fonction analyse exactement le texte transmis : elle ne lit pas seule le magazine, le fichier, l'équipement ou le monde.
- `delimiter` — Délimiteur facultatif. Sans cela, avec "" ou avec un seul espace " ", le texte est divisé par tous les caractères d'espacement Unicode, y compris les tabulations et les nouvelles lignes. Un autre délimiteur est la séquence exacte dans son intégralité : "::" signifie deux deux-points d'affilée, pas tous les deux-points. Les pièces vides sont jetées ; les parties non vides ne sont pas tronquées.

## Valeur de retour

int — nombre de pièces non vides. Une chaîne vide et une chaîne délimitée uniquement donnent 0. Il s'agit d'un compteur, pas de bool : 2 est également un résultat valide ; vérifiez le nombre > 0 ou la quantité exacte dont vous avez besoin.

## Comportement

- Fonctionne localement, sans packages ni actions de jeu. GetWord et UO.GetWord appellent le même gestionnaire ; GetWordCount et UO.GetWordCount sont également identiques. Chaque appel divise à nouveau l'intégralité du texte. Dans la boucle, enregistrez la quantité à l'avance ; Pour une analyse répétée et volumineuse, il est préférable de stocker les champs déjà analysés dans un tableau. Ce n'est pas un analyseur CSV : les guillemets ne protègent pas les délimiteurs, les colonnes vides sont perdues.
- GetWord · GetWordCount · IsNumeric

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. UO.GetWordCount - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- HasPoint accepte "1445 1690 0". Nécessite exactement trois mots et un texte numérique dans chacun, puis renvoie 1 ; sinon 0. Il s'agit uniquement d'un contrôle de forme, et non de la validité de la carte, des limites de coordonnées ou de la praticabilité. GetWordCount renvoie ici 3 et bool est renvoyé par notre assistant.
- HasPoint rejette en outre NaN et les infinis, que IsNumeric lui-même peut accepter. Les nombres finis fractionnaires sont autorisés ; Avant le mouvement, une vérification séparée de l'ensemble des coordonnées du jeu est requise.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWordCount — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- JoinPriorities obtient "mage||tank|archer|". Compte une fois trois éléments non vides, parcourt les indices 0..2 et renvoie "mage > tank > archer". Début, fin et répétition | ne créez pas de priorité distincte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.GetWordCount - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CountPlaces obtient "Britain::Bank:west::". Le séparateur :: donne deux champs, le champ vide de fin est supprimé : le résultat est 2. Unique : Bank:west ne divise pas le texte à l'intérieur. Il ne s'agit pas d'une liste de villes du client, mais d'un exemple de votre format de configuration.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
