[Українська](API-UO-StopAllScripts) · [Русский](RU-API-UO-StopAllScripts) · [English](EN-API-UO-StopAllScripts) · [Deutsch](DE-API-UO-StopAllScripts) · [Français](FR-API-UO-StopAllScripts) · [Italiano](IT-API-UO-StopAllScripts) · [Español](ES-API-UO-StopAllScripts) · [繁體中文](ZH-TW-API-UO-StopAllScripts) · [日本語](JA-API-UO-StopAllScripts) · [한국어](KO-API-UO-StopAllScripts)

# UO.StopAllScripts

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.StopAllScripts();
```

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour. Ne comparez pas l'appel à true/1. Vérifiez l'état en lisant séparément GetScriptState ; le résultat d'une telle lecture est 0 (pas de démarrage), 1 (en cours d'exécution), 2 (pause).

## Comportement

- Fonctionne uniquement avec les exécutions de la session en cours. Un onglet ouvert sans exécution n'est pas un lancement actif. L'arrêt ne supprime pas le fichier d'origine et ne déconnecte pas la connexion au serveur.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.
- Il n'y a pas d'arguments. Les procédures en cours d'exécution et suspendues, les requêtes en attente et la file d'attente de réexécution sont annulées. Le script appelant obtient également une annulation : ne mettez pas la sauvegarde/le rapport requis après cette commande. Les autres profils et processus ne sont pas affectés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Arrêt général inconditionnel - script direct

**Paramètres et déroulement de l’exécution :**

- La commande a des parenthèses vides. Effectuez la sauvegarde souhaitée avant d'appeler. Le contrôleur lui-même sera également arrêté.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.

```csharp
UO.StopAllScripts();
```

### 2. Arrêtez-vous à la mort du personnage - fonction de script

**Paramètres et déroulement de l’exécution :**

- Connected vérifie l'entrée dans le monde, Dead vérifie la mort. StopAllScripts n'est appelé que lorsque les deux conditions sont remplies ; l'exemple les vérifie une fois.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Arrêt général après cinq secondes - classe de script

**Paramètres et déroulement de l’exécution :**

- 5000 correspond aux millisecondes dans UO.Wait, pas au paramètre StopAllScripts. Une pause manuelle ou automatique du contrôleur peut retarder l'exécution ; Ce n'est pas une minuterie indépendante.
- Les indices sont dynamiques : les positions peuvent changer après la fin d'une autre exécution. Plusieurs appels API ne sont pas une opération atomique. Les exemples sont conçus pour l'absence de modifications parallèles dans la liste ; recherchez à nouveau le lancement souhaité avant l'action et ne stockez pas l'index via UO.Wait.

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```
