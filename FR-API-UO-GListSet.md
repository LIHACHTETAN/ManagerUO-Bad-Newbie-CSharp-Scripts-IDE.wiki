[Українська](API-UO-GListSet) · [Русский](RU-API-UO-GListSet) · [English](EN-API-UO-GListSet) · [Deutsch](DE-API-UO-GListSet) · [Français](FR-API-UO-GListSet) · [Italiano](IT-API-UO-GListSet) · [Español](ES-API-UO-GListSet) · [繁體中文](ZH-TW-API-UO-GListSet) · [日本語](JA-API-UO-GListSet) · [한국어](KO-API-UO-GListSet)

# UO.GListSet

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.GListSet(object? arg0, object? arg1);
```

Écrit une valeur nommée dans une liste temporaire : par exemple, graphic règles de butin ou compteur d'objets traités.

## Paramètres

- `nameValue` — object ? est converti en chaîne. Les noms sont comparés sans tenir compte de la casse : "bandage" et "BANDAGE" sont une clé. Un nom de chaîne non vide est recommandé ; un nom vide est également acceptable.

## Valeur de retour

void - aucun résultat ; une commande distincte, sans affectation.

## Comportement

- La liste appartient à l'instance d'exécution. Les autres exécutions de script ont leurs propres listes. GList n'est pas un stockage partagé entre profils ; ces commandes n'écrivent pas de fichier et n'entrent pas dans un état de profil enregistré. Le nouveau runtime obtient une liste vide. Ce n'est pas non plus une déclaration var/variable et non UO.SetGlobal.
- Le nouveau nom est ajouté à la fin. La répétition d'un nom qui ne respecte pas la casse remplace la signification et l'orthographe du nom à sa place d'origine. La lecture ne supprime rien. Vous ne pouvez pas effacer ou ajouter des enregistrements au milieu d'une recherche si vous avez besoin d'index stables.
- Les opérations sont locales : pas de paquets, pas de recherches d'objets, pas de latence. Set/Get recherche le nom de manière séquentielle ; pour des ensembles plus grands, utilisez Dictionary. Il n'existe pas de commande distincte pour supprimer une clé dans cette famille ; Effacer efface toutes les entrées.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. GListSet - 1 - script direct

**Paramètres et déroulement de l’exécution :**

- le bandage et l'or sont les noms des règles, les chiffres sont graphic. BANDAGE remplace la première entrée, n'en crée pas une troisième ; la sortie montre la commande.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSet — 2 — fonction de script

**Paramètres et déroulement de l’exécution :**

- traité commence par 0. Trois étapes incrémentent le compteur stocké jusqu'à 3 ; les objets du jeu ne bougent pas ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

### 3. GListSet - 3 - classe de scénario

**Paramètres et déroulement de l’exécution :**

- mode — chaîne, limite — nombre 2. Le mode sélectionne la branche, le numéro limite le traitement à deux étapes.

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
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
