[Українська](API-UO-FixWalk) · [Русский](RU-API-UO-FixWalk) · [English](EN-API-UO-FixWalk) · [Deutsch](DE-API-UO-FixWalk) · [Français](FR-API-UO-FixWalk) · [Italiano](IT-API-UO-FixWalk) · [Español](ES-API-UO-FixWalk) · [繁體中文](ZH-TW-API-UO-FixWalk) · [日本語](JA-API-UO-FixWalk) · [한국어](KO-API-UO-FixWalk)

# UO.FixWalk

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.FixWalk();
```

Imprime un avis indiquant que le correctif client natif existant FixWalk n'est pas requis par ClassicUO.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- La branche ExecuteLegacyManualAlias appelle uniquement SystemMessage. Il ne corrige pas le mouvement, la parole, les conteneurs ou le protocole réseau.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Avis de compatibilité - Script direct

**Paramètres et déroulement de l’exécution :**

- Le message décrit le manque de besoin de l'ancien correctif.

```csharp
UO.FixWalk();
```

### 2. Procédure d'appel - fonction script

**Paramètres et déroulement de l’exécution :**

- La procédure de compatibilité ne change pas le monde du jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

### 3. Suite du script - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après le message de diagnostic, l'exécution continue.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```
