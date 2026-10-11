[Українська](API-UO-MenuHookPresent) · [Русский](RU-API-UO-MenuHookPresent) · [English](EN-API-UO-MenuHookPresent) · [Deutsch](DE-API-UO-MenuHookPresent) · [Français](FR-API-UO-MenuHookPresent) · [Italiano](IT-API-UO-MenuHookPresent) · [Español](ES-API-UO-MenuHookPresent) · [繁體中文](ZH-TW-API-UO-MenuHookPresent) · [日本語](JA-API-UO-MenuHookPresent) · [한국어](KO-API-UO-MenuHookPresent)

# UO.MenuHookPresent

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.MenuHookPresent();
```

Lit la présence de hooks de menu enregistrés.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

Indicateur numérique int : 1 - _manager.HasMenuHooks, 0 - pas de crochets. Le menu lui-même est peut-être encore manquant.

## Comportement

- Lit la présence de hooks de menu enregistrés. N'attend pas un menu, ne vérifie pas le serveur Gump et ne consomme pas de hook.
- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Lit la présence de hooks de menu enregistrés.

```csharp
UO.Print(UO.MenuHookPresent());
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Lit la présence de hooks de menu enregistrés. N'attend pas un menu, ne vérifie pas le serveur Gump et ne consomme pas de hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Lit l'état local actuel. Il n’y a pas de package, de cible ou de mise à jour automatique ; les lectures individuelles peuvent voir différents états.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
