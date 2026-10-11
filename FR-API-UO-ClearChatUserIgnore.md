[Українська](API-UO-ClearChatUserIgnore) · [Русский](RU-API-UO-ClearChatUserIgnore) · [English](EN-API-UO-ClearChatUserIgnore) · [Deutsch](DE-API-UO-ClearChatUserIgnore) · [Français](FR-API-UO-ClearChatUserIgnore) · [Italiano](IT-API-UO-ClearChatUserIgnore) · [Español](ES-API-UO-ClearChatUserIgnore) · [繁體中文](ZH-TW-API-UO-ClearChatUserIgnore) · [日本語](JA-API-UO-ClearChatUserIgnore) · [한국어](KO-API-UO-ClearChatUserIgnore)

# UO.ClearChatUserIgnore

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ClearChatUserIgnore();
```

Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- La suppression des filtres ne supprime pas les entrées de l'historique ni n'annule les filtres de texte AddJournalIgnore.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. État clair - script direct

**Paramètres et déroulement de l’exécution :**

- Supprime tous les filtres de nom d'expéditeur insensibles à la casse JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

### 2. Effacer après l'installation - fonction de script

**Paramètres et déroulement de l’exécution :**

- Réactivez l'affichage des messages au nom du fournisseur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

### 3. Re-Purge - Classe de script

**Paramètres et déroulement de l’exécution :**

- Effacer un ensemble vide est acceptable et ne crée pas de nouveau paramètre.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```
