[Українська](API-UO-GetGumpCount) · [Русский](RU-API-UO-GetGumpCount) · [English](EN-API-UO-GetGumpCount) · [Deutsch](DE-API-UO-GetGumpCount) · [Français](FR-API-UO-GetGumpCount) · [Italiano](IT-API-UO-GetGumpCount) · [Español](ES-API-UO-GetGumpCount) · [繁體中文](ZH-TW-API-UO-GetGumpCount) · [日本語](JA-API-UO-GetGumpCount) · [한국어](KO-API-UO-GetGumpCount)

# UO.GetGumpCount

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetGumpCount();
```

Version courte GetGumpsCount : nombre de gumps de serveur actifs.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

int >= 0 — nombre de fenêtres, pas l'index de la dernière fenêtre. 0 — la liste est vide.

## Comportement

- Fonctionne avec les Gumps de serveur actifs. Le sac à dos, la carte, les paramètres et autres fenêtres locales ne sont pas inclus dans cette liste. Un appel lit les données dans le fil de jeu ; différents appels peuvent voir différents états de la liste.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier les fenêtres du serveur - script direct

**Paramètres et déroulement de l’exécution :**

- Il s'agit du nombre de Gumps du serveur, pas de l'index de la fenêtre ; Le sac à dos local et la carte ne sont pas inclus ici.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

### 2. Lire les ID de fenêtre ouverte - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Les index partent de zéro. La liste peut changer entre les appels, donc la quantité actuelle est vérifiée avant la lecture.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

### 3. Attendre la fenêtre chronométrée - classe de script

**Paramètres et déroulement de l’exécution :**

- L'attente est limitée par un timeout. La simple présence d’une fenêtre ne prouve pas qu’il s’agisse d’un gâchis nécessaire ; pour sélectionner, cochez-le ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```
