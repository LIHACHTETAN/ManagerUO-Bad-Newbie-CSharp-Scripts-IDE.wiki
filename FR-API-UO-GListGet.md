[Українська](API-UO-GListGet) · [Русский](RU-API-UO-GListGet) · [English](EN-API-UO-GListGet) · [Deutsch](DE-API-UO-GListGet) · [Français](FR-API-UO-GListGet) · [Italiano](IT-API-UO-GListGet) · [Español](ES-API-UO-GListGet) · [繁體中文](ZH-TW-API-UO-GListGet) · [日本語](JA-API-UO-GListGet) · [한국어](KO-API-UO-GListGet)

# UO.GListGet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GListGet(object? arg0);
```

Lit une valeur dans une liste temporaire par nom de règle ou de compteur.

## Paramètres

- `nameValue` — object ? est converti en chaîne. Les noms sont comparés sans tenir compte de la casse : "bandage" et "BANDAGE" sont une clé. Un nom de chaîne non vide est recommandé ; un nom vide est également acceptable.

## Valeur de retour

object ? — valeur enregistrée avec le même type. S'il n'y a pas de clé, int 0. Le 0 préservé est impossible à distinguer du GListGet absent ; vérifiez les noms.

## Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. GListGet - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- BANDAGE trouve la clé du bandage. 0x0E21 - Bandage graphic, pas son unique serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListGet — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- La fonction complète HasEntry parcourt les noms ; donc 0 en traitement est différent de manquant. Pour les clés propres, les noms ASCII sont utilisés ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListGet - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- délai — nombre de millisecondes ; UO.Wait est appelé uniquement pour une valeur comprise dans la plage 50–5000. L'exemple attend 350 ms.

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
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
