[Українська](API-UO-AddFindList) · [Русский](RU-API-UO-AddFindList) · [English](EN-API-UO-AddFindList) · [Deutsch](DE-API-UO-AddFindList) · [Français](FR-API-UO-AddFindList) · [Italiano](IT-API-UO-AddFindList) · [Español](ES-API-UO-AddFindList) · [繁體中文](ZH-TW-API-UO-AddFindList) · [日本語](JA-API-UO-AddFindList) · [한국어](KO-API-UO-AddFindList)

# UO.AddFindList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Ajoute la règle type/hue à l'ensemble nommé pour UO.FindList. L'ensemble permet de rechercher à plusieurs reprises plusieurs types d'objets ou de mobiles et de définir la priorité des types par ordre d'addition.

## Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` - Graphique/type d'un élément ou body mobile, pas son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés.
- `color` — Teinte d'un objet/corps, pas RGB. int 0..65535; 0 - régulier hue 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, sauter la couleur signifie n'importe quel hue lors de la recherche.

## Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

## Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- Les arguments sont stockés immédiatement ; la vérification numérique type/hue est effectuée à FindList. AddFindList ne recherche pas, ne transporte pas d'objets et n'ajoute pas serial à Ignore.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Préparez votre propre ensemble de butin et obtenez des résultats - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0EED est de l'or, 0x0F7A est le deuxième graphic de l'ensemble. Pour les autres données du serveur, remplacez les graphiques. La procédure complète BuildLoot est donnée ci-dessus.
- FindCount(item) lit le nombre d'unités d'une pile particulière ; GetFoundItems contient un serial distinct. Cet exemple n'effectue aucun transfert.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Rechercher uniquement un article de la couleur souhaitée dans le sac à dos - fonction script

**Paramètres et déroulement de l’exécution :**

- 0x0044 filtres hue ; ce n'est pas serial. backpack recherche le contenu direct du sac à dos. AddObject enregistre l'objet sélectionné sous un nom dans ce runtime.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Types de corps et valeurs de notoriété multiples – classe de script

**Paramètres et déroulement de l’exécution :**

- Dans chaque entrée, la couleur manquante signifie n'importe quel hue. La ligne « 5|6 » autorise deux codes de notoriété ; ce filtre exclut les éléments réguliers. La recherche n'attaque ni ne lance Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
