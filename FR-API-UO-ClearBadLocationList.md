[Українська](API-UO-ClearBadLocationList) · [Русский](RU-API-UO-ClearBadLocationList) · [English](EN-API-UO-ClearBadLocationList) · [Deutsch](DE-API-UO-ClearBadLocationList) · [Français](FR-API-UO-ClearBadLocationList) · [Italiano](IT-API-UO-ClearBadLocationList) · [Español](ES-API-UO-ClearBadLocationList) · [繁體中文](ZH-TW-API-UO-ClearBadLocationList) · [日本語](JA-API-UO-ClearBadLocationList) · [한국어](KO-API-UO-ClearBadLocationList)

# UO.ClearBadLocationList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearBadLocationList();
```

Supprime toutes les paires enregistrées par SetBadLocation.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

## Comportement

- Ne change pas la carte, les personnages ou les obstacles sur le serveur. Seule la liste d'exécution de l'application est effacée.
- Le tableau de chemins déjà reçu et l'instantané des interdictions de l'itinéraire en cours ne sont pas modifiés. Pour un nouveau résultat, répétez la demande de chemin ou recommencez le mouvement. La liste SetBadObject est effacée séparément.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Clear list - direct script

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas de paramètres.
- Il n'y a pas de valeur de retour.

```csharp
UO.ClearBadLocationList();
```

### 2. Démarrer un nouvel ensemble d'interdictions - fonction de script

**Paramètres et déroulement de l’exécution :**

- Tout d'abord, les paires précédentes sont supprimées, puis une nouvelle est ajoutée.
- Il ne s’agit pas d’un obstacle physique ni d’un changement de carte client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

### 3. Répéter le calcul après le nettoyage - classe de scénario

**Paramètres et déroulement de l’exécution :**

- L'objectif est de quatre cellules à l'est, Optimized=true, Accuracy=0.
- Un tableau vide après l'effacement peut être dû à une obstruction courante ou à une limite de recherche.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
