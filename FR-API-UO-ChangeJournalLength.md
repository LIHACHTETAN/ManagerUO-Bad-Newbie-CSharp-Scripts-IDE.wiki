[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ChangeJournalLength(object? arg0);
```

Modifie la limite de l'historique des journaux client conservée.

## Paramètres

- `newLength` — Nombre d'enregistrements à convertir en int. Limites d'exécution ci-dessous à 1 ; JournalManager limites des constantes supérieures.MAX_JOURNAL_HISTORY_COUNT.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Enregistre l'état.JournalLength, puis appelle SetJournalLength. JournalManager réduit l'historique existant en supprimant les entrées les plus anciennes vers une nouvelle limite. Les entrées filtrées et l'affichage du journal sont des mécanismes distincts.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Historique sur les enregistrements 100 - script direct

**Paramètres et déroulement de l’exécution :**

- La nouvelle limite limite le nombre d'enregistrements enregistrés.

```csharp
UO.ChangeJournalLength(100);
```

### 2. Historique minimal - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Lorsque la limite est réduite, les anciennes entrées sont supprimées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Entrée nulle - Classe de script

**Paramètres et déroulement de l’exécution :**

- Le zéro est normalisé à 1 plutôt que d'effacer le journal.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
