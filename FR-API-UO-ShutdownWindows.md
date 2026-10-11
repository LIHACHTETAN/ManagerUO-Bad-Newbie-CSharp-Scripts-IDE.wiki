[Українська](API-UO-ShutdownWindows) · [Русский](RU-API-UO-ShutdownWindows) · [English](EN-API-UO-ShutdownWindows) · [Deutsch](DE-API-UO-ShutdownWindows) · [Français](FR-API-UO-ShutdownWindows) · [Italiano](IT-API-UO-ShutdownWindows) · [Español](ES-API-UO-ShutdownWindows) · [繁體中文](ZH-TW-API-UO-ShutdownWindows) · [日本語](JA-API-UO-ShutdownWindows) · [한국어](KO-API-UO-ShutdownWindows)

# UO.ShutdownWindows

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.ShutdownWindows(object? arg0);
```

Rejette toujours une tentative d’arrêt de Windows à partir d’un script.

## Paramètres

- `state` - L'argument hérité est stocké dans la signature, mais n'est pas utilisé : tout appel est bloqué.

## Valeur de retour

Il n'y a pas de résultat normal : NativeSubrutineException avec le message "shutdownwindows est intentionnellement bloqué : les scripts ne peuvent pas arrêter Windows."

## Comportement

- ExecuteLegacyManualAlias lève immédiatement une exception. Aucun arrêt, redémarrage ou lancement d'un processus externe n'est effectué.
- Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Ils ne peuvent pas être utilisés comme condition d’un arrêt réussi.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Rejette toujours une tentative d’arrêt de Windows à partir d’un script.

```csharp
UO.ShutdownWindows(0);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- ExecuteLegacyManualAlias lève immédiatement une exception. Aucun arrêt, redémarrage ou lancement d'un processus externe n'est effectué.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ShutdownWindows(1);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Les trois exemples montrent délibérément des appels interdits et échouent lors de leur exécution. Ils ne peuvent pas être utilisés comme condition d’un arrêt réussi.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```
