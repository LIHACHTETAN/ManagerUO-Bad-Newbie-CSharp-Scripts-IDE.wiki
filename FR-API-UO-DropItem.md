[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Réinitialise un élément précédemment récupéré avec succès par Drag/DragItem dans le même runtime.

## Paramètres

- `MoveIntoID` — Destination série, backpack ou nom d'ensemble AddObject. Le chiffre 0 signifie terre. Utilisez backpack plutôt que self : cet argument de bas niveau résout self en serial d'un personnage.
- `X` — Pour un récipient — placer à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde X.
- `Y` — Pour un récipient — placer à l'intérieur de la gump (-1/65535 automatiquement) ; pour la terre - monde Y.
- `Z` — Réinitialiser la hauteur ; dans le conteneur généralement 0, au sol le point Z réel.

## Valeur de retour

int 1 - la réinitialisation a été envoyée et le curseur est marqué Dropped ; 0 - Il n'y a pas eu de DragItem réussi, le curseur a changé/n'est pas accessible ou l'affectation n'est pas valide. Métadonnées object ? la compatibilité ne change pas ce résultat. Ce n'est pas une quantité ou un serial.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- Les quatre arguments sont requis. Cette option ne reprend pas l'élément ; Drop et MoveItem effectuent un report complet serial.
- On vérifie que c'est bien l'élément mémorisé par ce runtime qui est retenu. Un objet pris par quelqu’un d’autre ou pris à la main ne doit pas tomber accidentellement.
- Après l'envoi, la mémoire de capture est effacée. Le paramètre GrabDelay ajoute une pause au flux de script. Une panne de serveur est possible après le retour.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Espace sac à dos automatique - script direct

**Paramètres et déroulement de l’exécution :**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- La capture réussie est vérifiée avant la publication.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Espace à l'intérieur du coffre - fonction script

**Paramètres et déroulement de l’exécution :**

- la poitrine est spécifiée via AddObject. X=60/Y=70 — coordonnées dans son gump.
- montant=10 fait référence au Drag, DropItem n'a pas son propre montant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Placer au sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- MoveIntoID=0 sélectionne clairement le terrain.
- X/Y/Z est le point du monde, pas les coordonnées du conteneur.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
