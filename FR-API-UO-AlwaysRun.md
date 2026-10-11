[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Lit ou modifie le paramètre de fonctionnement constant du profil ClassicUO actuel.

## Paramètres

- `enabled` - `0` désactive le fonctionnement constant ; toute valeur non nulle l'active.

## Valeur de retour

Le formulaire sans argument renvoie `1` si le paramètre est activé, `0` sinon. La forme d'argument renvoie `null`.

## Comportement

- La valeur est lue à partir du profil actuel. Le paramètre change `AlwaysRun` et enregistre le profil actuel. Sans profil actif, le getter renvoie `0` et le setter signale une erreur dans le journal client et ne modifie pas le paramètre.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. Activez l'exécution constante et enregistrez les paramètres de profil actuels. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Activez l'exécution constante et enregistrez les paramètres de profil actuels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. Désactivez l'exécution constante uniquement si elle est actuellement activée. - cours de script

**Paramètres et déroulement de l’exécution :**

- Désactivez l'exécution constante uniquement si elle est actuellement activée.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
