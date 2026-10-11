[Українська](API-UO-DeleteFindList) · [Русский](RU-API-UO-DeleteFindList) · [English](EN-API-UO-DeleteFindList) · [Deutsch](DE-API-UO-DeleteFindList) · [Français](FR-API-UO-DeleteFindList) · [Italiano](IT-API-UO-DeleteFindList) · [Español](ES-API-UO-DeleteFindList) · [繁體中文](ZH-TW-API-UO-DeleteFindList) · [日本語](JA-API-UO-DeleteFindList) · [한국어](KO-API-UO-DeleteFindList)

# UO.DeleteFindList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Supprime toutes les définitions qui correspondent au préfixe list, list/type ou list/type/color spécifié. Vous permet de supprimer un type d'élément ou un hue spécifique, tout en conservant le reste des règles définies.

## Paramètres

- `list` — Le nom de l'ensemble de règles, par exemple "butin". Passez la chaîne sans le | : ce caractère est utilisé comme séparateur au sein de l'enregistrement. Le nom n'est pas sensible à la casse. Il ne s'agit pas d'un conteneur serial ou d'un tableau d'éléments trouvés.
- `type` - Graphique/type d'un élément ou body mobile, pas son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés. Pour supprimer, le texte du champ est comparé ; sauter supprime toutes les entrées de nom.
- `color` — Teinte d'un objet/corps, pas RGB. int 0..65535; 0 - régulier hue 0, -1 ou 0xFFFF - n'importe lequel. Dans AddFindList, sauter la couleur signifie n'importe quel hue lors de la recherche. Pour la suppression, il s'agit d'un champ littéral, pas d'un caractère générique : -1 supprime uniquement les entrées avec -1 explicitement stockées. L'omission de la couleur supprime toutes les entrées de liste/type indépendamment de hue.

## Valeur de retour

void : Aucune valeur de retour. N'attribuez pas l'appel à une variable et ne le testez pas sur true/1. L'état des définitions peut être déduit UO.InfoFindList() ; la recherche elle-même est lancée séparément via UO.FindList().

## Comportement

- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.
- DeleteFindList(list,type,-1) ne supprime pas l'enregistrement à deux paramètres AddFindList(list,type) : il ne possède pas de troisième champ. Les doublons correspondants sont tous supprimés ; une correspondance inexistante ne change rien.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Exclure toutes les couleurs du même type - script direct

**Paramètres et déroulement de l’exécution :**

- Deux arguments suppriment les deux entrées dorées : à la fois hue et hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Supprimez un seul hue - fonction de script

**Paramètres et déroulement de l’exécution :**

- Trois arguments : couleurs, graphic or, spécifique hue. Il ne reste plus que hue 0. Dans d'autres ensembles, ce graphic n'est pas supprimé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3. Supprimer l'ensemble entier et créer un remplacement - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un argument supprime toutes les anciennes entrées. Si les règles ont été spécifiées par la ligne "0x0190", supprimez-les avec la même ligne ou supprimez l'ensemble par son nom.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```
