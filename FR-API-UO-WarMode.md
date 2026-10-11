[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Lit ou interroge le mode de combat du personnage.

## Paramètres

- `mode` - Facultatif int : 0 est désactivé, toute valeur non nulle est activée. Le formulaire sans arguments lit uniquement.

## Valeur de retour

Aucun argument Drapeau numérique int : 1 - Joueur actuel en mode combat, 0 - mode paisible/aucun joueur. Avec le mode - null, il n'y a aucun résultat.

## Comportement

- WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la demande n'est pas exécutée.
- N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate ne constitue pas une confirmation en ligne.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit ou interroge le mode de combat du personnage.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- WarMode() lit Player.InWarMode localement. WarMode(mode) appelle GameActions.ToggleWarMode avec le mode sélectionné ; sans Player, la demande n'est pas exécutée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- N'attribuez pas le résultat d'un formulaire avec un argument à une variable. Une relecture immédiate ne constitue pas une confirmation en ligne.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
