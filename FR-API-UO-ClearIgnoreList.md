[Українська](API-UO-ClearIgnoreList) · [Русский](RU-API-UO-ClearIgnoreList) · [English](EN-API-UO-ClearIgnoreList) · [Deutsch](DE-API-UO-ClearIgnoreList) · [Français](FR-API-UO-ClearIgnoreList) · [Italiano](IT-API-UO-ClearIgnoreList) · [Español](ES-API-UO-ClearIgnoreList) · [繁體中文](ZH-TW-API-UO-ClearIgnoreList) · [日本語](JA-API-UO-ClearIgnoreList) · [한국어](KO-API-UO-ClearIgnoreList)

# UO.ClearIgnoreList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

Réinitialise les exceptions de recherche. Avec un nom - un seul ensemble type/hue. Aucun argument - tous les ensembles nommés et tous les serial ajoutés via Ignore. Il est utile de démarrer un nouveau tri avec des règles claires.

## Paramètres

- `list` — Nom arbitraire non vide, par exemple "loot_skip". Le nom n'est pas sensible à la casse. Ce n'est pas le nom de l'élément, ni le conteneur serial, ni le nom de FindList. Facultatif. Son absence signifie une réinitialisation générale, et pas seulement de la liste active.

## Valeur de retour

void - aucune valeur. Utiliser sur une ligne séparée sans var result = et sans vérifier =true. La commande modifie le filtre local ; ne renvoie pas le nombre d'éléments et n'envoie rien au serveur.

## Comportement

- ClearIgnoreList("name") est équivalent en résultat à DeleteIgnoreList("name"). Une chaîne vide n'est pas autorisée ici ; pour désactiver sans supprimer, utilisez SelectIgnoreList("").
- La liste nommée contient les règles graphic/type + hue, et la liste régulière Ignore contient la serial spécifique. Ce sont des filtres différents : ils sont combinés lorsque la recherche les prend en charge. Les objets restent visibles et accessibles pour diriger UseObject/MoveItem ; ce n'est pas Hide ou interdiction d'actions.
- Le nom de la liste n'est pas sensible à la casse ; les espaces de bord sont supprimés. Une liste nommée est active, initialement par défaut. AddIgnoreList ne le sélectionne pas automatiquement. SelectIgnoreList("") désactive uniquement le filtre nommé.
- Les règles s'appliquent aux nouvelles recherches, y compris aux éléments téléchargés APRÈS leur ajout. Le tableau déjà reçu et le résultat précédent FindCount ne sont recalculés qu'après une nouvelle recherche. Ne sélectionnez pas une liste avec la règle -1,-1 sauf si vous souhaitez tout exclure.
- Le filtre prend en compte FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx et les sélections étendues GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, le cas échéant, contourne à la fois serial et type/hue. L'énumération complète GetContent/GetEquipment, GetWorldItems() sans arguments, et l'énumération verbale FindMobile(humain, proche,...) n'utilisent pas ces règles.
- GetIgnoreList renvoie uniquement serial explicitement ajouté ; les lignes de la liste nommée ne sont pas incluses dans ce tableau. IgnoreReset efface l'intégralité du filtre serial, IgnoreOff(serial) supprime une exception serial ; les règles nommées sont conservées. ClearIgnoreList() sans arguments efface les deux vues.
- L'état appartient à l'état général des scripts du profil client ; le changement affecte les autres scripts ayant cet état. Les paramètres sont inclus dans l'instantané enregistré. Après avoir modifié les règles, un autre script peut déjà effectuer une recherche avec l'instantané précédemment pris - la prochaine recherche verra la mise à jour.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Effacer l'ensemble temporaire, conserver le reste - script direct

**Paramètres et déroulement de l’exécution :**

- Supprimé temporairement, Keep continue d'exclure les robes. La liste régulière serial n'est pas effacée.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

### 2. Démarrer la recherche sans exceptions précédentes - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sans arguments, les deux types d'exceptions sont levées. Les anciennes variables/tableaux ne sont pas effacés. Le nouveau FindType régénère le résultat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Remplacer le contenu de l'ensemble - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les anciennes règles de tri ont été supprimées avant que de nouvelles soient ajoutées : tout l'or et uniquement la coloration 0x0044 sur la robe. Entre des commandes distinctes, un autre script peut voir un état intermédiaire.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```
