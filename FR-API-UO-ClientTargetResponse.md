[Українська](API-UO-ClientTargetResponse) · [Русский](RU-API-UO-ClientTargetResponse) · [English](EN-API-UO-ClientTargetResponse) · [Deutsch](DE-API-UO-ClientTargetResponse) · [Français](FR-API-UO-ClientTargetResponse) · [Italiano](IT-API-UO-ClientTargetResponse) · [Español](ES-API-UO-ClientTargetResponse) · [繁體中文](ZH-TW-API-UO-ClientTargetResponse) · [日本語](JA-API-UO-ClientTargetResponse) · [한국어](KO-API-UO-ClientTargetResponse)

# UO.ClientTargetResponse

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ClientTargetResponse();
```

Copie le résultat du dernier ClientRequest* local dans un tableau.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

Tableau de cinq int : [0]=serial objet (0 près du sol/statique), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Un tableau vide est renvoyé avant la sélection, après avoir été réinitialisé par une nouvelle requête, ou lors d'une annulation ou d'une sélection inappropriée. Manquant hue, carte, index de couche statique et attribut terrestre/statique. Ce n'est pas un objet avec des champs nommés.

## Comportement

- La lecture ne consomme pas le résultat : il peut être relu. Le nouveau ClientRequest* le remplace.
- Vérifiez toujours ArrayLength(result)=5 avant d'accéder aux index.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Sélectionnez un élément ou un personnage - script direct

**Paramètres et déroulement de l’exécution :**

- 5000 — cliquez sur le délai d'attente en millisecondes. La nouvelle requête réinitialise le résultat précédent.
- Un tableau de cinq champs indique l'objet sélectionné. result[0] est serial, pas type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lire les coordonnées de la tuile sélectionnée - fonction script

**Paramètres et déroulement de l’exécution :**

- résultat[1] - graphic, résultat[2]/[3]/[4] - X/Y/Z. La tuile monde serial a un résultat[0] égal à 0.
- Le type, les coordonnées et serial sont des champs distincts. Il n'y a pas d'index de couche statique dans ce tableau.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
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

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Cancel est une réponse, mais pas un objet - classe de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget annule la sélection locale ; le rappel renvoie un résultat vide.
- ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas au résultat[0] sans vérifier la longueur.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
