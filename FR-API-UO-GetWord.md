[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Obtient un seul mot ou champ à partir du texte. Utile pour analyser les coordonnées, une liste de priorités ou les paramètres de script enregistrés.

## Paramètres

- `value` — Chaîne source. La fonction analyse exactement le texte transmis : elle ne lit pas seule le magazine, le fichier, l'équipement ou le monde.
- `wordIndex` — Index entier du mot de 0 : 0 est le premier, 1 est le second. Un index négatif et un index non inférieur au nombre de mots renvoient une chaîne vide.
- `delimiter` — Délimiteur facultatif. Sans cela, avec "" ou avec un seul espace " ", le texte est divisé par tous les caractères d'espacement Unicode, y compris les tabulations et les nouvelles lignes. Un autre délimiteur est la séquence exacte dans son intégralité : "::" signifie deux deux-points d'affilée, pas tous les deux-points. Les pièces vides sont jetées ; les parties non vides ne sont pas tronquées.

## Valeur de retour

string — la partie non vide sélectionnée, ou "" s'il n'y a pas d'index. Il s'agit d'un texte, pas de ID, d'un type ou d'un nombre : pour le nombre, vérifiez IsNumeric séparément et convertissez la valeur.

## Comportement

- Fonctionne localement, sans packages ni actions de jeu. GetWord et UO.GetWord appellent le même gestionnaire ; GetWordCount et UO.GetWordCount sont également identiques. Chaque appel divise à nouveau l'intégralité du texte. Dans la boucle, enregistrez la quantité à l'avance ; Pour une analyse répétée et volumineuse, il est préférable de stocker les champs déjà analysés dans un tableau. Ce n'est pas un analyseur CSV : les guillemets ne protègent pas les délimiteurs, les colonnes vides sont perdues.
- GetWord · GetWordCount · IsNumeric

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. UO.GetWord - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- ReadX reçoit la chaîne "move 1445 1690". Teste trois mots et le nom bouge ; l'index 1 sélectionne X. IsNumeric vérifie le texte, Convertir. ToInt32 renvoie 1445. Ceci est juste une ventilation de la configuration ; le personnage ne bouge pas. Si le formulaire est incorrect, -1 est renvoyé.
- ReadX nécessite également l'intégralité de X dans la plage 0..65535 avant Convert.ToInt32 ; NaN, l'infini et le fractionnaire X sont rejetés. Y n'est pas testé ici.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWord — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- PriorityAt obtient la liste "mage||tank|archer|" et index=1. Séparateur | supprime les éléments vides, le résultat est donc un réservoir. Les noms sont arbitraires ; ici, ils n'enregistrent pas ClassMask et ne vérifient pas les vêtements. Utilisez les mêmes règles de division lors du comptage et de la sélection.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ReadPlace divise "Britain::Bank:west" avec le délimiteur exact ::. L'index 1 renvoie Bank:west, en laissant les deux points internes. S'il n'y a pas exactement deux parties non vides, l'assistant renvoie "". Les espaces autour des pièces sont préservés.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
