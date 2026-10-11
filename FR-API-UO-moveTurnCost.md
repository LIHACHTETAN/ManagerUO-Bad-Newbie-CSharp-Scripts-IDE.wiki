[Українська](API-UO-moveTurnCost) · [Русский](RU-API-UO-moveTurnCost) · [English](EN-API-UO-moveTurnCost) · [Deutsch](DE-API-UO-moveTurnCost) · [Français](FR-API-UO-moveTurnCost) · [Italiano](IT-API-UO-moveTurnCost) · [Español](ES-API-UO-moveTurnCost) · [繁體中文](ZH-TW-API-UO-moveTurnCost) · [日本語](JA-API-UO-moveTurnCost) · [한국어](KO-API-UO-moveTurnCost)

# UO.moveTurnCost

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? arg0);
```

Coût supplémentaire du changement de direction lors de la recherche d'un chemin.

## Paramètres

- `value` — Nouvelle valeur facultative. Entier >=0, négatif devient 0. C'est le poids du parcours, pas des millisecondes : un pas droit coûte 10, un pas en diagonale 14, et c'est un ajout par tour.

## Valeur de retour

int est la valeur actuellement stockée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état d'exécution et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas de disputes, l’État ne change pas.
- value est la valeur numérique de ce paramètre.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

### 2. Définir une valeur explicite - Fonction de script

**Paramètres et déroulement de l’exécution :**

- valeur=14. Entier >=0, négatif devient 0. C'est le poids du parcours, pas des millisecondes : un pas droit coûte 10, un pas en diagonale 14, et c'est un ajout par tour.
- appliqué montre la valeur économisée, et non la réussite de l'objectif.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Appliquer à une section du script - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent stocke le paramètre initial ; NewMoveXY est limité à 3000 ms.
- La dernière commande restaure le réglage après le retour du mouvement normal.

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
