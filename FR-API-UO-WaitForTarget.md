[Українська](API-UO-WaitForTarget) · [Русский](RU-API-UO-WaitForTarget) · [English](EN-API-UO-WaitForTarget) · [Deutsch](DE-API-UO-WaitForTarget) · [Français](FR-API-UO-WaitForTarget) · [Italiano](IT-API-UO-WaitForTarget) · [Español](ES-API-UO-WaitForTarget) · [繁體中文](ZH-TW-API-UO-WaitForTarget) · [日本語](JA-API-UO-WaitForTarget) · [한국어](KO-API-UO-WaitForTarget)

# UO.WaitForTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.WaitForTarget(object? arg0);
```

Attend que le curseur cible actif apparaisse dans le délai imparti.

## Paramètres

- `MaxWaitTimeMS` — Attente maximale en millisecondes. Les valeurs nulles et négatives donnent un contrôle immédiat ; Ce n'est pas une attente interminable.

## Valeur de retour

int 1 — le curseur était actif lors de la vérification ; 0 - timeout sans curseur. La cible de rappel locale satisfait également à ce test. Ceci ne constitue pas une confirmation de l'utilisation du WaitTarget préparé : la réponse automatique a peut-être déjà utilisé le curseur avant la vérification.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

## Comportement

- La vérification est effectuée avec des pauses allant jusqu'à 25 ms dans le fil de script et peut être interrompue en l'arrêtant.
- La méthode elle-même ne crée pas de réticule ni ne sélectionne de cible.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Attendez la vue des compétences - script direct

**Paramètres et déroulement de l’exécution :**

- MaxWaitTimeMS=3000, alors self est sélectionné.
- WaitTargetSelf n'est pas prédéfini : cet exemple répond explicitement.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Une vérification - fonction de script

**Paramètres et déroulement de l’exécution :**

- MaxWaitTimeMS=0.
- prêt - 1 ou 0 ; Il n'y a pas de longue pause.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

### 3. Gérer le délai d'attente - Classe de script

**Paramètres et déroulement de l’exécution :**

- 500 - une demi-seconde.
- L'absence de vue peut signifier que l'action a échoué ou est en cours de traitement automatique : consultez le journal de jeu.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
