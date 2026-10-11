[Українська](API-UO-ClientRequestObjectTarget) · [Русский](RU-API-UO-ClientRequestObjectTarget) · [English](EN-API-UO-ClientRequestObjectTarget) · [Deutsch](DE-API-UO-ClientRequestObjectTarget) · [Français](FR-API-UO-ClientRequestObjectTarget) · [Italiano](IT-API-UO-ClientRequestObjectTarget) · [Español](ES-API-UO-ClientRequestObjectTarget) · [繁體中文](ZH-TW-API-UO-ClientRequestObjectTarget) · [日本語](JA-API-UO-ClientRequestObjectTarget) · [한국어](KO-API-UO-ClientRequestObjectTarget)

# UO.ClientRequestObjectTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClientRequestObjectTarget();
```

Ouvre un réticule local pour sélectionner manuellement un élément ou un personnage.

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

### 2. Cancel est une réponse, mais pas un objet - fonction de script

**Paramètres et déroulement de l’exécution :**

- CancelTarget annule la sélection locale ; le rappel renvoie un résultat vide.
- ClientTargetResponsePresent donne 1, mais la longueur du tableau est 0. N'accédez pas au résultat[0] sans vérifier la longueur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
```

### 3. Sélectionnez un objet et enregistrez la référence nommée - Classe de script

**Paramètres et déroulement de l’exécution :**

- La réponse contient cinq champs ; serial est dans le résultat[0]. Le délai d'attente et l'annulation ne produisent pas de serial utilisable.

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
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```
