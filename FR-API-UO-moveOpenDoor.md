[Українська](API-UO-moveOpenDoor) · [Русский](RU-API-UO-moveOpenDoor) · [English](EN-API-UO-moveOpenDoor) · [Deutsch](DE-API-UO-moveOpenDoor) · [Français](FR-API-UO-moveOpenDoor) · [Italiano](IT-API-UO-moveOpenDoor) · [Español](ES-API-UO-moveOpenDoor) · [繁體中文](ZH-TW-API-UO-moveOpenDoor) · [日本語](JA-API-UO-moveOpenDoor) · [한국어](KO-API-UO-moveOpenDoor)

# UO.moveOpenDoor

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? arg0);
```

Tentatives d'ouvrir les portes dans le sens de la marche.

## Paramètres

- `value` — Nouvelle valeur facultative. 0 s'éteint, non nul devient 1. Un openDoors explicite dans NewMoveXY/MoveXYZ remplace cet indicateur pour la durée de l'appel.

## Valeur de retour

int est la valeur actuellement stockée. Sans argument, il lit seulement ; avec un argument renvoie la valeur après avoir appliqué les règles ci-dessus. Il s’agit d’un paramètre et non du résultat d’un mouvement.

## Comportement

- Le paramètre est stocké dans l'état d'exécution et est utilisé par les commandes correspondantes au démarrage ; la modification n'écrase pas automatiquement le chemin déjà construit.
- Le retour de la valeur d'origine est affiché pour une exécution normale. Après un crash, les lignes de récupération suivantes ne sont pas exécutées.
- La valeur par défaut est 0. En 1 les cellules de porte sont considérées comme praticables pendant A* ; une tentative d'ouverture d'une porte adjacente spécifique est effectuée avant l'étape. S'il n'y a aucun objet porte connu, la requête OpenDoor est utilisée.
- Ce drapeau ne ferme pas la porte lui-même. Fermer une porte ouverte par un personnage est un paramètre client distinct ; une porte verrouillée ou une interdiction de serveur peut perturber l'itinéraire.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Paramètres de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas de disputes, l’État ne change pas.
- value est la valeur numérique de ce paramètre.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

### 2. Définir une valeur explicite - Fonction de script

**Paramètres et déroulement de l’exécution :**

- valeur=1. 0 s'éteint, non nul devient 1. Un openDoors explicite dans NewMoveXY/MoveXYZ remplace cet indicateur pour la durée de l'appel.
- appliqué montre la valeur économisée, et non la réussite de l'objectif.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveOpenDoor(1);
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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
