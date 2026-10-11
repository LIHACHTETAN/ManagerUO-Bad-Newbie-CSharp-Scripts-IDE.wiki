[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearBadObjectList();
```

Supprime toutes les règles type/hue/radius ajoutées par SetBadObject dans le runtime actuel.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

## Comportement

- Il n'y a pas de paramètres. Rappeler lorsque la liste est vide est sûr.
- Ne nettoie pas SetBadLocation et n’élimine pas les obstructions naturelles. Une nouvelle demande de mouvement ou de chemin utilise la liste effacée ; l'itinéraire précédemment démarré enregistre son propre instantané.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Réinitialiser les règles d'article - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; l'appel est enregistré sur une ligne distincte.
- Il n'y a aucun résultat true/false et il n'y a pas de nombre de règles supprimées.

```csharp
UO.ClearBadObjectList();
```

### 2. Remplacer l'ensemble de règles - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Après l'effacement, seul type=0x398C de n'importe quelle couleur est ajouté.
- Radius=2 exclut un carré 5×5 autour des éléments appropriés dans l'itinéraire suivant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. Recalculer le chemin après réinitialisation complète des interdictions d'application - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux listes sont indépendantes : les deux commandes sont appelées pour réinitialiser les deux.
- Les trois carrés à l’est sont un exemple de cible. La praticabilité de la carte, l'altitude et la limite de recherche sont préservées ; un tableau vide est toujours un résultat valide.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
