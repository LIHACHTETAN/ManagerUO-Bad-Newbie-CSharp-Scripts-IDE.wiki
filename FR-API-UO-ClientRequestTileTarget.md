[Українська](API-UO-ClientRequestTileTarget) · [Русский](RU-API-UO-ClientRequestTileTarget) · [English](EN-API-UO-ClientRequestTileTarget) · [Deutsch](DE-API-UO-ClientRequestTileTarget) · [Français](FR-API-UO-ClientRequestTileTarget) · [Italiano](IT-API-UO-ClientRequestTileTarget) · [Español](ES-API-UO-ClientRequestTileTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestTileTarget) · [日本語](JA-API-UO-ClientRequestTileTarget) · [한국어](KO-API-UO-ClientRequestTileTarget)

# UO.ClientRequestTileTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClientRequestTileTarget();
```

Ouvre un réticule local pour sélectionner manuellement un point/une tuile ou un objet.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

## Comportement

- Le résultat précédent de ce runtime est réinitialisé. La commande revient immédiatement, sans attendre un clic.
- Le résultat se lit ClientTargetResponse après WaitForClientTargetResponse ou ClientTargetResponsePresent.
- L'arrêt d'une procédure en cours supprime la portée qui lui appartient dans la trame la plus proche. Si une autre requête a déjà remplacé le curseur, son annulation n'est pas affectée.
- Un réticule de l’interface client ne peut pas être utilisé simultanément pour deux sélections manuelles indépendantes. Ne démarrez pas une nouvelle demande tant que la précédente n'a pas été traitée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire les coordonnées de la tuile sélectionnée - script direct

**Paramètres et déroulement de l’exécution :**

- résultat[1] - graphic, résultat[2]/[3]/[4] - X/Y/Z. La tuile monde serial a un résultat[0] égal à 0.
- Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Enregistrer les coordonnées de la cellule sélectionnée - fonction script

**Paramètres et déroulement de l’exécution :**

- Pour la cellule, X/Y/Z sont dans les champs 2/3/4. Chaînes de magasins mondiaux ; graphic et serial ne remplacent pas ici les coordonnées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

### 3. Abandonner la sélection de cellule locale - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget remplace le curseur local. La présence d'un rappel après annulation ne signifie pas la présence d'une sélection réussie.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```
