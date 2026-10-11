[Українська](API-UO-Version) · [Русский](RU-API-UO-Version) · [English](EN-API-UO-Version) · [Deutsch](DE-API-UO-Version) · [Français](FR-API-UO-Version) · [Italiano](IT-API-UO-Version) · [Español](ES-API-UO-Version) · [繁體中文](ZH-TW-API-UO-Version) · [日本語](JA-API-UO-Version) · [한국어](KO-API-UO-Version)

# UO.Version

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Version();
```

Imprime le nom et la version d'exécution du produit.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias sort bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.
- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Imprime le nom et la version d'exécution du produit.

```csharp
UO.Version();
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias sort bridge.RuntimeProductName et bridge.RuntimeProductVersion via SystemMessage. Il s'agit d'une chaîne de journal et non du numéro de version renvoyé.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Version();
    UO.Help();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Modifie ou affiche uniquement les données locales spécifiées. Cette commande n'a pas de confirmation du serveur.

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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```
