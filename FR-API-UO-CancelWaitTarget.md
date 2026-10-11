[Українська](API-UO-CancelWaitTarget) · [Русский](RU-API-UO-CancelWaitTarget) · [English](EN-API-UO-CancelWaitTarget) · [Deutsch](DE-API-UO-CancelWaitTarget) · [Français](FR-API-UO-CancelWaitTarget) · [Italiano](IT-API-UO-CancelWaitTarget) · [Español](ES-API-UO-CancelWaitTarget) · [繁體中文](ZH-TW-API-UO-CancelWaitTarget) · [日本語](JA-API-UO-CancelWaitTarget) · [한국어](KO-API-UO-CancelWaitTarget)

# UO.CancelWaitTarget

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CancelWaitTarget();
```

Efface les réponses préparées en forme de croix.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ne pas utiliser comme true/false, serial ou type. Métadonnées object ? pour les formulaires compatibles ne change pas le résultat réel void.

## Comportement

- Les réponses déjà envoyées au serveur ne sont pas rappelées.
- Le curseur ouvert reste actif ; il peut être traité manuellement ultérieurement.
- La file d'attente est commune au client : son effacement s'applique aux réponses préparées de toutes les procédures.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Annuler la préparation - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- La réponse en attente à self est supprimée.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

### 2. Remplacer un point - fonction de script préalablement préparé

**Paramètres et déroulement de l’exécution :**

- 1445/1690/0 est un exemple d'un nouveau point dans le monde.
- Les anciennes réponses sont supprimées avant de fixer un nouvel objectif.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. Refuser après expiration du délai - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=1000 ms est une limitation de cet exemple.
- La file d'attente restante est vérifiée, pas la réussite de la compétence. S'il n'y a pas de réticule du serveur, la prochaine commande étrangère ne recevra pas l'ancienne réponse.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
