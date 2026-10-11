[Українська](API-UO-DragItem) · [Русский](RU-API-UO-DragItem) · [English](EN-API-UO-DragItem) · [Deutsch](DE-API-UO-DragItem) · [Français](FR-API-UO-DragItem) · [Italiano](IT-API-UO-DragItem) · [Español](ES-API-UO-DragItem) · [繁體中文](ZH-TW-API-UO-DragItem) · [日本語](JA-API-UO-DragItem) · [한국어](KO-API-UO-DragItem)

# UO.DragItem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.DragItem(object? arg0, object? arg1);
```

Récupère un élément spécifique et s'en souvient pour DropItem ce runtime.

## Paramètres

- `ObjID` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `Count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove.

## Valeur de retour

int 1 — le client a accepté la hausse ; 0 - article non trouvé ou PickUp refusé. Métadonnées de compatibilité object ? ne signifie pas un type de résultat arbitraire. Ce n'est pas serial.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- Les deux arguments sont requis. Il n’y a pas d’attente de confirmation intégrée ; le formulaire Drag(id,amount,timeout) ajoute une attente pour le Picking local.
- Après une capture réussie, terminez l'action DropItem. Un élément récupéré manuellement par la souris ne définit pas la mémoire DragItem de ce runtime.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Augmenter la pile entière - script direct

**Paramètres et déroulement de l’exécution :**

- ObjID=loot via AddObject, Count=0 est la pile entière.
- La deuxième équipe laisse tomber le même objet ramassé.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Augmenter cinq unités - fonction de script

**Paramètres et déroulement de l’exécution :**

- Remplacez ObjID par votre serial. Count=5 fait référence aux unités de la même pile.
- L'emplacement 44/55 se trouve à l'intérieur du sac à dos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Afficher l'échec de la capture - Classe de script

**Paramètres et déroulement de l’exécution :**

- picked — int 1/0.
- N'appelez pas DropItem après un échec de capture : le curseur peut appartenir à une autre activité.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
