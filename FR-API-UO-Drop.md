[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Effectue un transfert complet de l'élément spécifié, par défaut au sol sous le personnage.

## Paramètres

- `object` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `ObjID` — Série d'un élément/caractère spécifique : numéro, chaîne hexadécimale/décimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus ou nom enregistré AddObject. Ce n'est pas type. L'objet doit être chargé ; vérifiez Exists avant d'agir.
- `count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. En abrégé, sans compter, c'est 0.
- `Count` — Nombre d'unités dans une pile. 0 ou une valeur négative signifie la pile entière ; le positif est limité par la quantité disponible. Ce n'est PAS le nombre de stacks qui limite MassMove. En abrégé, sans compter, c'est 0.
- `destination` - Uniquement sous la forme à trois arguments : Numéro de série du conteneur ou nom de l'ensemble AddObject ; backpack/self/my choisissez un sac à dos, receiving/catchbag - SetCatchBag, et sans lui un sac à dos. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sont valides lorsqu'ils sont résolus dans le bon conteneur. ground ou 0 sélectionne explicitement le terrain ; -1—le même sélecteur de sac à dos. Un nom inconnu ou non spécifié provoque une erreur avant que l'élément ne soit capturé. Sans argument de destination, le sac à dos est utilisé.
- `X` - Uniquement sous forme de cinq arguments : destination du monde X sur terre.
- `Y` — Monde Y pour la forme à cinq arguments.
- `Z` — Hauteur du monde pour la forme à cinq arguments.

## Valeur de retour

int 1—demande de transfert complet acceptée par le client ; 0 - échec. La forme compatible à cinq arguments a les métadonnées de object?, mais renvoie en réalité également int 1/0. Il ne s'agit pas d'une réinitialisation du DragItem précédemment pris : utilisez DropItem pour cela.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- Les formulaires avec les arguments 1, 2, 3 et 5 sont enregistrés. Il n’existe pas de formulaire à quatre arguments.
- Drop(item) transfère la totalité de la pile au sol en dessous ; Drop(item,count) spécifie les unités ; Drop(item,count,destination) autorise le conteneur.
- Drop(item,count,X,Y,Z) signifie toujours atterrir. Pour un conteneur avec des coordonnées gump, utilisez MoveItem.
- Des restrictions de levage, DropCheckCoord et de vérification du serveur s'appliquent. L'équipe n'attend pas de confirmation séparée de livraison.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Toute la pile est sous vos pieds - un script direct

**Paramètres et déroulement de l’exécution :**

- object=loot via AddObject, count=0 par défaut.
- Destination - le point actuel du personnage au sol.

```csharp
var ok = UO.Drop("loot");
```

### 2. Cinq unités dans un sac à dos - fonction de script

**Paramètres et déroulement de l’exécution :**

- count=5 unités d'une pile ; destination=backpack.
- Le troisième argument ici est un conteneur, pas X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3. Point explicite sur le terrain - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Remplacez ObjID par votre serial ; Count=0 pile entière ; X/Y/Z=1445/1690/0.
- Pour ce formulaire, la troisième valeur est X. Le Drag préliminaire n'est pas nécessaire.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
