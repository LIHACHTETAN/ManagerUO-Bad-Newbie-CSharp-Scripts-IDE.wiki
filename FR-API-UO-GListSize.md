[Українська](API-UO-GListSize) · [Русский](RU-API-UO-GListSize) · [English](EN-API-UO-GListSize) · [Deutsch](DE-API-UO-GListSize) · [Français](FR-API-UO-GListSize) · [Italiano](IT-API-UO-GListSize) · [Español](ES-API-UO-GListSize) · [繁體中文](ZH-TW-API-UO-GListSize) · [日本語](JA-API-UO-GListSize) · [한국어](KO-API-UO-GListSize)

# UO.GListSize

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GListSize();
```

Compte les entrées nommées dans une liste temporaire pour vérifier le vide ou limiter la force brute.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int >= 0 — le nombre de noms uniques, pas le nombre d'éléments ou d'unités dans les piles.

## Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. GListSize - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- Un ensemble vide arrête la procédure avant que les règles ne soient traitées.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSize — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- Les deux règles sont itérées sur les indices 0 et 1 ; la condition i < Taille ne permet pas d'accéder à l'index 2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListSize - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La substitution BANDAGE n'augmente pas le nombre de noms ; avant et après La taille est 2.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
