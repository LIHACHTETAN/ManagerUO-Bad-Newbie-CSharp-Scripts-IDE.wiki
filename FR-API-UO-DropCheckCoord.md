[Українська](API-UO-DropCheckCoord) · [Русский](RU-API-UO-DropCheckCoord) · [English](EN-API-UO-DropCheckCoord) · [Deutsch](DE-API-UO-DropCheckCoord) · [Français](FR-API-UO-DropCheckCoord) · [Italiano](IT-API-UO-DropCheckCoord) · [Español](ES-API-UO-DropCheckCoord) · [繁體中文](ZH-TW-API-UO-DropCheckCoord) · [日本語](JA-API-UO-DropCheckCoord) · [한국어](KO-API-UO-DropCheckCoord)

# UO.DropCheckCoord

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

Lit ou modifie la vérification de la plage de coordonnées lors du dépôt d'objets au sol.

## Paramètres

- `value` — Valeur facultative : 0 désactive, int non nul est activé. Sans argument, l'état est seulement lu.

## Valeur de retour

int 0/1 — état actuel après un éventuel enregistrement ; les deux formes renvoient un nombre.

## Comportement

- MoveItemChecked lorsqu'il est attribué à un terrain et que le drapeau est allumé, rejette la distance Chebyshev X/Y supérieure aux cellules 2 du personnage. La vérification ne modifie pas les coordonnées et ne vérifie pas l'autorisation de transfert du serveur. Les affectations de conteneurs ne se limitent pas à cet indicateur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Indicateur de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Read renvoie le paramètre normalisé actuel.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

### 2. Activer la protection de plage - fonction de script

**Paramètres et déroulement de l’exécution :**

- Les transferts terrestres via MoveItemChecked sont désormais limités à deux cases.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

### 3. Restaurer les paramètres - Classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur d'origine est enregistrée et restaurée explicitement.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```
