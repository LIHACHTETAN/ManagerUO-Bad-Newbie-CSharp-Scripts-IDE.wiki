[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

Supprime une règle d'équipement personnalisée ou toutes les règles du runtime de script actuel. Utile avant de reconfigurer des ensembles ou de désactiver la priorité temporaire.

## Paramètres

- `name` — Nom facultatif transmis à SetClassMask. Le cas n'est pas important. Sans arguments, toutes les règles de ce runtime sont supprimées. Ce n'est pas une chaîne de priorité : "mage|tank" n'est pas autorisé ici ; supprimez-en un à la fois ou appelez sans arguments.

## Valeur de retour

int — nombre de règles supprimées. Avec le nom 1 signifie supprimé, 0 - une telle règle n'existait pas. Sans arguments, 0..N, et non un indicateur booléen, est renvoyé. Par conséquent, comparez le résultat global avec > 0, et non avec true.

## Comportement

- N'annule pas une attaque déjà envoyée et n'arrête pas le script. Ne change pas l'équipement du personnage.
- Une fois supprimé, le nom reste inconnu du prochain AttackNearest. Supprimez-le également de classMask ou enregistrez-le à nouveau ; un nom inconnu bloque toute sélection.
- Les temps d'exécution des autres personnes et leurs règles ne sont pas affectés. Pour une recherche régulière sans cours, utilisez classMask=-1 plutôt que l'ensemble de vêtements obligatoire vide.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Supprimez la classe temporaire et utilisez la classe restante - script direct

**Paramètres et déroulement de l’exécution :**

- La suppression ne change pas d’arme et ne met pas fin au combat. Cela ne fait que modifier la classification ultérieure.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Recréer toutes les règles pour une autre tâche - fonction de script

**Paramètres et déroulement de l’exécution :**

- supprimé — nombre de règles supprimées. Un nouvel ensemble est créé dans le même runtime, sans redémarrer le client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Réinitialiser les règles et accéder à la cible immédiate normale - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Ne transmettez pas le nom distant : le résultat serait 0. -1 désactive uniquement les vêtements ; d'autres filtres continuent de fonctionner.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
