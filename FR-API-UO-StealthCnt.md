[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.StealthCnt();
```

Lit le compteur de décalage de furtivité local du personnage.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int est la somme accumulée max(abs(deltaX),abs(deltaY)) entre les appels à IsHidden. Il ne s'agit pas d'un nombre garanti d'étapes furtives du serveur ni de la limite restante.

## Comportement

- Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, compare avec les X/Y enregistrés précédemment, ajoute le décalage et met à jour les coordonnées.
- Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n’augmente pas le compteur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit le compteur de décalage de furtivité local du personnage.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Sans Player ou lorsque Player n'est pas masqué, réinitialise count=0 et enregistre le X/Y actuel (ou -1). En mode furtif, compare avec les X/Y enregistrés précédemment, ajoute le décalage et met à jour les coordonnées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le compteur change au fur et à mesure de sa lecture. Les allers-retours entre les appels peuvent être ignorés ; changer Z sans X/Y n’augmente pas le compteur.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
