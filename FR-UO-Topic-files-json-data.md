[Українська](UO-Topic-files-json-data) · [Русский](RU-UO-Topic-files-json-data) · [English](EN-UO-Topic-files-json-data) · [Deutsch](DE-UO-Topic-files-json-data) · [Français](FR-UO-Topic-files-json-data) · [Italiano](IT-UO-Topic-files-json-data) · [Español](ES-UO-Topic-files-json-data) · [繁體中文](ZH-TW-UO-Topic-files-json-data) · [日本語](JA-UO-Topic-files-json-data) · [한국어](KO-UO-Topic-files-json-data)

# Fichiers / JSON / Données

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Fichiers, JSON, tableaux et collections C# et assistants compatibles UO. Les fonctions intégrées C# sont écrites sans UO.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Fichier | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| JSON Analyser | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| JSON Charger | [C# et bibliothèque standard](FR-CSharp-Language-Manual))) |
| JSON Enregistrer | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| JSON Stringifier | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| Liste | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| Dictionnaire | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| Tableaux | [C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual) |
| MemoryStream | [C# et bibliothèque standard](FR-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Collections de compatibilité

UO.GetArrayLength · [UO.GetWord](FR-UO-Topic-files-json-data#uogetword-1) · [UO.GetWordCount](FR-UO-Topic-files-json-data#uogetwordcount)

### Random Valeurs

[UO.Random](FR-UO-Topic-files-json-data#uorandom)

[C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual) · [C# et bibliothèque standard](FR-CSharp-Language-Manual)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetArrayLength

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-files-json-data#uogetarraylength-1)

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### UO.GetWord

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-files-json-data#uogetword-1)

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

## Référence complète des commandes

---

<a name="uo-getarraylength"></a>
## UO.GetArrayLength

[Українська](UO-Topic-files-json-data#uogetarraylength-1) · [Русский](RU-UO-Topic-files-json-data#uogetarraylength-1) · [English](EN-UO-Topic-files-json-data#uogetarraylength-1) · [Deutsch](DE-UO-Topic-files-json-data#uogetarraylength-1) · [Français](FR-UO-Topic-files-json-data#uogetarraylength-1) · [Italiano](IT-UO-Topic-files-json-data#uogetarraylength-1) · [Español](ES-UO-Topic-files-json-data#uogetarraylength-1) · [繁體中文](ZH-TW-UO-Topic-files-json-data#uogetarraylength-1) · [日本語](JA-UO-Topic-files-json-data#uogetarraylength-1) · [한국어](KO-UO-Topic-files-json-data#uogetarraylength-1)

<a name="uo-getarraylength-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetArrayLength(object? arg);
```

Compte les cellules du tableau immédiat pour une itération limitée et une lecture d'index sécurisée.

<a name="uo-getarraylength-paramètres"></a>
### Paramètres

<a name="uo-getarraylength-valeur-de-retour"></a>
### Valeur de retour

int >= 0. Un Array vide et une valeur d'un autre type donnent 0 : le résultat seul ne peut pas vérifier le type. Il s'agit d'une quantité, pas de bool ni du dernier indice.

<a name="uo-getarraylength-comportement"></a>
### Comportement

- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.
- Vérifie le type de valeur et lit Array.Length sans parcourir ni additionner. déclarer les valeurs des variables (2) crée trois cellules, index 0..2, y compris les vides.
- Les éléments imbriqués ne sont pas comptés de manière récursive. Pour une chaîne, il y a Len, pour List/Dictionary, il y a leur Count. UO.GetArrayLength est un nom compatible pour le même chèque local.

<a name="uo-getarraylength-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getarraylength-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetArrayLength(new[] { 10, 20, 30 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getarraylength-1-ajouter-des-quantités-à-partir-dune-liste-limitée---script-direct"></a>
#### 1. Ajouter des quantités à partir d'une liste limitée - script direct

**Paramètres et déroulement de l’exécution :**

- déclarer les montants variables (2) crée trois entrées. La boucle parcourt les indices 0..2 et renvoie 150. Les quantités sont ajoutées par cycle et non par ArrayLength.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

<a name="uo-getarraylength-2-compter-séparément-les-points-et-les-champs-de-coordonnées---fonction-de-script"></a>
#### 2. Compter séparément les points et les champs de coordonnées - fonction de script

**Paramètres et déroulement de l’exécution :**

- Il y a deux points du tableau sur l'itinéraire, chacun avec trois cellules de coordonnées. Le résultat est 2|3, pas six. Le personnage ne bouge pas.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

<a name="uo-getarraylength-3-vérifier-le-premier-index---classe-de-script"></a>
#### 3. Vérifier le premier index - Classe de script

**Paramètres et déroulement de l’exécution :**

- La ligne donne 0 ; Main ne renvoie aucune route avant d'accéder à l'index. La vérification convient également à un tableau vide, mais ne fait pas de distinction entre ces cas.
- Vérification locale : n'envoie pas de requête au serveur, ne déplace pas les éléments et ne modifie pas le tableau. Les exemples contiennent des données de formation, pas un inventaire en direct.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getarraylength-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getarraylength-uogetarraylengtharg--uogetarraylengthany"></a>
#### `UO.GetArrayLength(arg)` — `UO.GetArrayLength(Any)`

**Paramètres:** `arg` (Any)

**Résultat:** `dynamic` / `Any`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InternalSubrutines.GetArrayLength`](FR-Runtime-Helpers-E#helper-ee0f76bf3ef1645f).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getword"></a>
## UO.GetWord

[Українська](UO-Topic-files-json-data#uogetword-1) · [Русский](RU-UO-Topic-files-json-data#uogetword-1) · [English](EN-UO-Topic-files-json-data#uogetword-1) · [Deutsch](DE-UO-Topic-files-json-data#uogetword-1) · [Français](FR-UO-Topic-files-json-data#uogetword-1) · [Italiano](IT-UO-Topic-files-json-data#uogetword-1) · [Español](ES-UO-Topic-files-json-data#uogetword-1) · [繁體中文](ZH-TW-UO-Topic-files-json-data#uogetword-1) · [日本語](JA-UO-Topic-files-json-data#uogetword-1) · [한국어](KO-UO-Topic-files-json-data#uogetword-1)

<a name="uo-getword-signatures-c"></a>
### Signatures C#

```csharp
string UO.GetWord(object? value, object? wordIndex);
string UO.GetWord(object? value, object? wordIndex, object? delimiter);
```

Obtient un seul mot ou champ à partir du texte. Utile pour analyser les coordonnées, une liste de priorités ou les paramètres de script enregistrés.

<a name="uo-getword-paramètres"></a>
### Paramètres

- `value` — Chaîne source. La fonction analyse exactement le texte transmis : elle ne lit pas seule le magazine, le fichier, l'équipement ou le monde.
- `wordIndex` — Index entier du mot de 0 : 0 est le premier, 1 est le second. Un index négatif et un index non inférieur au nombre de mots renvoient une chaîne vide.
- `delimiter` — Délimiteur facultatif. Sans cela, avec "" ou avec un seul espace " ", le texte est divisé par tous les caractères d'espacement Unicode, y compris les tabulations et les nouvelles lignes. Un autre délimiteur est la séquence exacte dans son intégralité : "::" signifie deux deux-points d'affilée, pas tous les deux-points. Les pièces vides sont jetées ; les parties non vides ne sont pas tronquées.

<a name="uo-getword-valeur-de-retour"></a>
### Valeur de retour

string — la partie non vide sélectionnée, ou "" s'il n'y a pas d'index. Il s'agit d'un texte, pas de ID, d'un type ou d'un nombre : pour le nombre, vérifiez IsNumeric séparément et convertissez la valeur.

<a name="uo-getword-comportement"></a>
### Comportement

- Fonctionne localement, sans packages ni actions de jeu. GetWord et UO.GetWord appellent le même gestionnaire ; GetWordCount et UO.GetWordCount sont également identiques. Chaque appel divise à nouveau l'intégralité du texte. Dans la boucle, enregistrez la quantité à l'avance ; Pour une analyse répétée et volumineuse, il est préférable de stocker les champs déjà analysés dans un tableau. Ce n'est pas un analyseur CSV : les guillemets ne protègent pas les délimiteurs, les colonnes vides sont perdues.
- GetWord · GetWordCount · IsNumeric

<a name="uo-getword-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getword-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetWord("red green blue", 1);
UO.Print("GetWord: " + Convert.ToString(result));
```

<a name="uo-getword-1-uogetword---1---script-direct"></a>
#### 1. UO.GetWord - 1 - script direct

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

<a name="uo-getword-2-uogetword--2--fonction-de-script"></a>
#### 2. UO.GetWord — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- PriorityAt obtient la liste "mage||tank|archer|" et index=1. Séparateur | supprime les éléments vides, le résultat est donc un réservoir. Les noms sont arbitraires ; ici, ils n'enregistrent pas ClassMask et ne vérifient pas les vêtements. Utilisez les mêmes règles de division lors du comptage et de la sélection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

<a name="uo-getword-3-uogetword---3---classe-de-scénario"></a>
#### 3. UO.GetWord - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- ReadPlace divise "Britain::Bank:west" avec le délimiteur exact ::. L'index 1 renvoie Bank:west, en laissant les deux points internes. S'il n'y a pas exactement deux parties non vides, l'assistant renvoie "". Les espaces autour des pièces sont préservés.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getword-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getword-uogetwordvalue-wordindex--uogetwordstringinteger"></a>
#### `UO.GetWord(value, wordIndex)` — `UO.GetWord(String,Integer)`

**Paramètres:** `value` (String), `wordIndex` (Integer)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](FR-Runtime-Helpers-6#helper-62767f59c1ed5eff).
- [`InjectionScript.Runtime.InjectionApi.GetWord`](FR-Runtime-Helpers-4#helper-43a601d890170d61): `GetWord(value,wordIndex," ")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```

<a name="uo-getword-uogetwordvalue-wordindex-delimiter--uogetwordstringintegerstring"></a>
#### `UO.GetWord(value, wordIndex, delimiter)` — `UO.GetWord(String,Integer,String)`

**Paramètres:** `value` (String), `wordIndex` (Integer), `delimiter` (String)

**Résultat:** `string` / `String`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](FR-Runtime-Helpers-4#helper-43a601d890170d61).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](FR-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getwordcount"></a>
## UO.GetWordCount

[Українська](UO-Topic-files-json-data#uogetwordcount) · [Русский](RU-UO-Topic-files-json-data#uogetwordcount) · [English](EN-UO-Topic-files-json-data#uogetwordcount) · [Deutsch](DE-UO-Topic-files-json-data#uogetwordcount) · [Français](FR-UO-Topic-files-json-data#uogetwordcount) · [Italiano](IT-UO-Topic-files-json-data#uogetwordcount) · [Español](ES-UO-Topic-files-json-data#uogetwordcount) · [繁體中文](ZH-TW-UO-Topic-files-json-data#uogetwordcount) · [日本語](JA-UO-Topic-files-json-data#uogetwordcount) · [한국어](KO-UO-Topic-files-json-data#uogetwordcount)

<a name="uo-getwordcount-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetWordCount(object? value);
int UO.GetWordCount(object? value, object? delimiter);
```

Compte les champs de texte non vides. Vous permet de vérifier le nombre de coordonnées avant l'analyse et de déterminer les limites d'énumération de la liste.

<a name="uo-getwordcount-paramètres"></a>
### Paramètres

- `value` — Chaîne source. La fonction analyse exactement le texte transmis : elle ne lit pas seule le magazine, le fichier, l'équipement ou le monde.
- `delimiter` — Délimiteur facultatif. Sans cela, avec "" ou avec un seul espace " ", le texte est divisé par tous les caractères d'espacement Unicode, y compris les tabulations et les nouvelles lignes. Un autre délimiteur est la séquence exacte dans son intégralité : "::" signifie deux deux-points d'affilée, pas tous les deux-points. Les pièces vides sont jetées ; les parties non vides ne sont pas tronquées.

<a name="uo-getwordcount-valeur-de-retour"></a>
### Valeur de retour

int — nombre de pièces non vides. Une chaîne vide et une chaîne délimitée uniquement donnent 0. Il s'agit d'un compteur, pas de bool : 2 est également un résultat valide ; vérifiez le nombre > 0 ou la quantité exacte dont vous avez besoin.

<a name="uo-getwordcount-comportement"></a>
### Comportement

- Fonctionne localement, sans packages ni actions de jeu. GetWord et UO.GetWord appellent le même gestionnaire ; GetWordCount et UO.GetWordCount sont également identiques. Chaque appel divise à nouveau l'intégralité du texte. Dans la boucle, enregistrez la quantité à l'avance ; Pour une analyse répétée et volumineuse, il est préférable de stocker les champs déjà analysés dans un tableau. Ce n'est pas un analyseur CSV : les guillemets ne protègent pas les délimiteurs, les colonnes vides sont perdues.
- GetWord · GetWordCount · IsNumeric

<a name="uo-getwordcount-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getwordcount-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetWordCount("red green blue");
UO.Print("GetWordCount: " + Convert.ToString(result));
```

<a name="uo-getwordcount-1-uogetwordcount---1---script-direct"></a>
#### 1. UO.GetWordCount - 1 - script direct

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

<a name="uo-getwordcount-2-uogetwordcount--2--fonction-de-script"></a>
#### 2. UO.GetWordCount — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- JoinPriorities obtient "mage||tank|archer|". Compte une fois trois éléments non vides, parcourt les indices 0..2 et renvoie "mage > tank > archer". Début, fin et répétition | ne créez pas de priorité distincte.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-getwordcount-3-uogetwordcount---3---classe-de-scénario"></a>
#### 3. UO.GetWordCount - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- CountPlaces obtient "Britain::Bank:west::". Le séparateur :: donne deux champs, le champ vide de fin est supprimé : le résultat est 2. Unique : Bank:west ne divise pas le texte à l'intérieur. Il ne s'agit pas d'une liste de villes du client, mais d'un exemple de votre format de configuration.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getwordcount-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-getwordcount-uogetwordcountvalue--uogetwordcountstring"></a>
#### `UO.GetWordCount(value)` — `UO.GetWordCount(String)`

**Paramètres:** `value` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](FR-Runtime-Helpers-8#helper-8114e5dcdc5389d5).
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](FR-Runtime-Helpers-F#helper-f9e5e3193e9db113): `GetWordCount(value," ")`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```

<a name="uo-getwordcount-uogetwordcountvalue-delimiter--uogetwordcountstringstring"></a>
#### `UO.GetWordCount(value, delimiter)` — `UO.GetWordCount(String,String)`

**Paramètres:** `value` (String), `delimiter` (String)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](FR-Runtime-Helpers-F#helper-f9e5e3193e9db113).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](FR-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-random"></a>
## UO.Random

[Українська](UO-Topic-files-json-data#uorandom) · [Русский](RU-UO-Topic-files-json-data#uorandom) · [English](EN-UO-Topic-files-json-data#uorandom) · [Deutsch](DE-UO-Topic-files-json-data#uorandom) · [Français](FR-UO-Topic-files-json-data#uorandom) · [Italiano](IT-UO-Topic-files-json-data#uorandom) · [Español](ES-UO-Topic-files-json-data#uorandom) · [繁體中文](ZH-TW-UO-Topic-files-json-data#uorandom) · [日本語](JA-UO-Topic-files-json-data#uorandom) · [한국어](KO-UO-Topic-files-json-data#uorandom)

<a name="uo-random-signatures-c"></a>
### Signatures C#

```csharp
int UO.Random(object? max);
int UO.Random(object? min, object? max);
```

Renvoie un entier aléatoire. La nouvelle forme UO.Random(min, max) sélectionne le nombre FROM min TO max inclus. La forme précédente UO.Random(max) est conservée : elle sélectionne de 0 à max−1. Le résultat peut être stocké dans une variable et utilisé comme délai, coordonnée, index ou condition.

<a name="uo-random-paramètres"></a>
### Paramètres

- `min` — Le premier argument de la forme à deux arguments SEULEMENT est la limite inférieure incluse, un entier de −2147483648 à 2147483647. Peut être négatif, nul ou positif. Ne devrait pas dépasser le maximum. Dans la forme à un argument, il n'y a pas de minimum et le nombre transmis signifie maximum.
- `max` — Sous forme de deux arguments, le deuxième argument, y compris la limite supérieure int de −2147483648 à 2147483647. Dans l'ancienne forme à un argument, un seul argument, EXCLU limite supérieure, un entier de 0 à 2147483647 ; Random(0) renvoie 0. Un maximum négatif sous forme d’un seul argument n’est pas autorisé.

<a name="uo-random-valeur-de-retour"></a>
### Valeur de retour

int est un entier pseudo-aléatoire. Avec deux arguments min ≤ résultat ≤ max ; les deux frontières peuvent tomber. Avec un argument positif 0 ≤ résultat < max. La répétition d'un numéro tiré précédemment est acceptable : l'équipe ne sélectionne pas de numéros sans répétitions.

<a name="uo-random-comportement"></a>
### Comportement

- Exactement deux formulaires sont pris en charge : UO.Random(max) et UO.Random(min, max). Un appel sans arguments n'est pas enregistré. Pour une plage « de et vers », utilisez deux arguments.
- Random(5, 5) renvoie toujours 5. Random(10, 1) signale une erreur de plage : les limites ne sont pas échangées silencieusement. Random(-10, -1) est correct car −10 est inférieur à −1.
- Les deux frontières sont des entiers int ; pour les fractions décimales, vous pouvez sélectionner des unités entières de l'échelle souhaitée, puis les diviser. Par exemple, Random(0, 100) / 100.0 donne des valeurs discrètes de 0 à 1 par incréments de 0,01.
- La gamme complète de Random(-2147483648, 2147483647) est acceptable. L'implémentation n'ajoute pas 1 à max int et ne déborde donc pas à la limite supérieure. Pour les plages larges, la suppression des valeurs supplémentaires est utilisée afin que le reste de la division ne biaise pas la sélection.
- L'appel calcule le numéro localement, n'envoie pas de paquets et ne se met pas en pause. Pour une pause aléatoire, transmettez le résultat à UO.Wait. Votre script doit maintenir la latence minimale requise par le serveur.
- Stockez le résultat dans var si vous avez besoin du même nombre plusieurs fois. Deux appels distincts à Random peuvent renvoyer des valeurs différentes. La commande ne vérifie pas si la case sélectionnée est valable pour le déplacement ou le transfert : ceci est vérifié par la commande de jeu correspondante.

<a name="uo-random-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-random-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Random(10);
UO.Print("Random: " + Convert.ToString(result));
```

<a name="uo-random-1-nombre-aléatoire-de-1-à-6---script-direct"></a>
#### 1. Nombre aléatoire de 1 à 6 - script direct

**Paramètres et déroulement de l’exécution :**

- min devient inférieur = 1, max devient supérieur = 6. Il y a exactement six valeurs possibles : 1, 2, 3, 4, 5 et 6.
- roll stocke un numéro reçu. Print affiche exactement ceci ; Convert.ToString convertit int en chaîne. L'exécuter à nouveau peut donner le même numéro.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

<a name="uo-random-2-pause-aléatoire-entre-350-et-700-millisecondes---fonction-script"></a>
#### 2. Pause aléatoire entre 350 et 700 millisecondes - fonction script

**Paramètres et déroulement de l’exécution :**

- min=350 et max=700 définissent les limites de délai activées. Le résultat, tel que 350, 512 ou 700, est écrit dans un délai.
- UO.Wait reçoit un argument de retard en millisecondes. La pause se produit à UO.Wait ; Random calcule uniquement le nombre.
- Choisissez la limite inférieure en fonction des actions et des exigences de votre serveur. Le délai aléatoire ne remplace pas l'attente que le serveur réponde si l'action suivante nécessite cette réponse.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

<a name="uo-random-3-sélectionnez-lune-des-trois-actions-comme-condition---classe-de-scénario"></a>
#### 3. Sélectionnez l'une des trois actions comme condition - classe de scénario

**Paramètres et déroulement de l’exécution :**

- min=1, max=3 : le choix est 1, 2 ou 3. Chaque branche correspond à l'un des numéros valides.
- L'appel à Random est exécuté une fois avant le if. Si vous le rappelez dans chaque condition, ce seront des élections différentes.
- Remplacez Print par les actions souhaitées dans votre script, en conservant les vérifications de condition, de plage et de réponse du serveur pour ces actions.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-random-4-sélectionnez-un-emplacement-pour-massmove-à-lintérieur-du-sac-à-dos---script-direct"></a>
#### 4. Sélectionnez un emplacement pour MassMove à l'intérieur du sac à dos - script direct

**Paramètres et déroulement de l’exécution :**

- Premier Random : min=50, max=90, résultat x. Deuxièmement : min=60, max=100, résultat y. Il s'agit de deux coordonnées indépendantes à l'intérieur du conteneur, et non de coordonnées d'écran ou de coordonnées de carte.
- Dans MassMove delay=350 ms, quantité=10 éléments entiers, type=0 est déterminé par le premier transfert manuel, destination=backpack, x/y sont extraits des variables, z=0.
- Après la commande, faites glisser l'échantillon avec la souris depuis le conteneur d'origine. Toute cette inclusion de MassMove utilise une position sélectionnée. La randomisation de la position de chaque élément individuel nécessite une boucle avec MoveItem séparé plutôt qu'un seul appel à MassMove.
- Sélectionnez la plage X/Y dans la zone disponible de votre sac à dos. Le serveur peut modifier l'emplacement des éléments.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

<a name="uo-random-5-décalage-négatif-par-rapport-à-la-coordonnée-dorigine---fonction-script"></a>
#### 5. Décalage négatif par rapport à la coordonnée d'origine - fonction script

**Paramètres et déroulement de l’exécution :**

- Dans les deux appels min=−2 et max=2 : −2, −1, 0, 1, 2 sont possibles. GetX/GetY lit les coordonnées du personnage sans arguments.
- x/y est juste une cellule calculée dans un carré autour du caractère. Cet exemple ne démarre pas le mouvement ni ne lance d'objets.
- Une cellule aléatoire peut être infranchissable ou au-delà du bord de la carte. Avant l'action du jeu, utilisez les vérifications appropriées des coordonnées et de l'itinéraire.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

<a name="uo-random-6-compatibilité-maintenue-avec-randommax---classe-de-scénario"></a>
#### 6. Compatibilité maintenue avec Random(max) - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Dans Random(count) il n'y a que max=10 : pas de limite supérieure, 0..9 possible. Le numéro 10 n'apparaît pas.
- Dans Random(0, count−1) min=0 et max=9 inclus : la plage valide est la même, mais l'appel fait un nouveau choix indépendant.
- le nombre doit être positif pour la sélection de l'index. Le cas spécial compatible Random(0)=0 ne signifie pas que la collection vide a un élément à l'index 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

<a name="uo-random-7-limites-égales-et-plage-complète-int---script-direct"></a>
#### 7. Limites égales et plage complète int - script direct

**Paramètres et déroulement de l’exécution :**

- min=7 et max=7 donnent un seul résultat 7.
- min=−100 et max=−50 ne donnent que des nombres négatifs, incluant les deux limites.
- Le dernier appel couvre l'intégralité du bit 32 signé int. Son résultat peut être positif, négatif ou nul.
- Les frontières passent du plus petit au plus grand. L'appel erroné à Random(10, 1) s'arrête avec le message min ne doit pas dépasser max ; il n'est pas nécessaire de l'utiliser pour une plage inversée.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-random-implémentation-de-la-commande"></a>
### Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-random-uorandommax--uorandominteger"></a>
#### `UO.Random(max)` — `UO.Random(Integer)`

**Paramètres:** `max` (Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Random`](FR-Runtime-Helpers-A#helper-a767e5ec40eb6013).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Random(int max)

        {

            lock (randomSync) return random.Next(max);

        }
```

<a name="uo-random-uorandommin-max--uorandomintegerinteger"></a>
#### `UO.Random(min, max)` — `UO.Random(Integer,Integer)`

**Paramètres:** `min` (Integer), `max` (Integer)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Random`](FR-Runtime-Helpers-7#helper-728aeedd59e7f6e1).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Random(int min, int max)

        {

            if (min > max)

                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");

            if (min == max) return min;

            long count = (long)max - min + 1;

            lock (randomSync)

            {

                if (count <= int.MaxValue)

                    return (int)(min + (long)random.Next((int)count));



                // Inclusive Int32.MaxValue and the full signed range must not

                // overflow. Rejection avoids modulo bias; reuse the four bytes.

                const ulong domain = 1UL << 32;

                ulong limit = domain - domain % (ulong)count;

                uint sample;

                do

                {

                    random.NextBytes(randomRangeBytes);

                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);

                } while (sample >= limit);

                return (int)(min + (long)(sample % (ulong)count));

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
