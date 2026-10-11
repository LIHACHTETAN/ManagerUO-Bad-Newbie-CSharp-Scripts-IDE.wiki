[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetAbilityID(object? arg0);
```

Résout un nom de capacité d'arme ou une chaîne numérique dans le répertoire client ID.

## Paramètres

- `abilityName` - string : nom AbilityData, enum Nom de la capacité ou décimal ID. Les espaces/ponctuations sont supprimés lors de la comparaison des noms et ne sont pas sensibles à la casse.

## Valeur de retour

int 1..AbilityData.Abilities.Length - capacité connue ; 0 est un nom inconnu, une chaîne normalisée vide ou un ID numérique en dehors du répertoire.

## Comportement

- ResolveClassicUOAbilityId analyse d'abord la décimale int, puis compare le répertoire normalisé et les noms d'énumération. La commande n'active pas la capacité et ne vérifie pas la compatibilité avec l'arme actuelle.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Résoudre le nom - script direct

**Paramètres et déroulement de l’exécution :**

- Le nombre représente le ID du catalogue, pas l'utilisation de la capacité.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2. Chaîne numérique - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La ligne 1 parcourt le chemin numérique du résolveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3. Nom inconnu - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un nom manquant renvoie 0.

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```
