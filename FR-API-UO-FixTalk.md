[Українська](API-UO-FixTalk) · [Русский](RU-API-UO-FixTalk) · [English](EN-API-UO-FixTalk) · [Deutsch](DE-API-UO-FixTalk) · [Français](FR-API-UO-FixTalk) · [Italiano](IT-API-UO-FixTalk) · [Español](ES-API-UO-FixTalk) · [繁體中文](ZH-TW-API-UO-FixTalk) · [日本語](JA-API-UO-FixTalk) · [한국어](KO-API-UO-FixTalk)

# UO.FixTalk

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.FixTalk();
```

Imprime un avis indiquant que le correctif client natif existant FixTalk n'est pas requis par ClassicUO.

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
UO.FixTalk();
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
    UO.FixTalk();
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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```
