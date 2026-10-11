[Українська](API-UO-GetFlags) · [Русский](RU-API-UO-GetFlags) · [English](EN-API-UO-GetFlags) · [Deutsch](DE-API-UO-GetFlags) · [Français](FR-API-UO-GetFlags) · [Italiano](IT-API-UO-GetFlags) · [Español](ES-API-UO-GetFlags) · [繁體中文](ZH-TW-API-UO-GetFlags) · [日本語](JA-API-UO-GetFlags) · [한국어](KO-API-UO-GetFlags)

# UO.GetFlags

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetFlags(object? arg0);
```

Lit le masque de bits Entity.Flags à partir d’un objet local connu.

## Paramètres

- `id` — Numéro de série de l'objet ou nom pris en charge de l'objet self/backpack/lasttarget/saved ; les chaînes numériques et les chaînes 0x sont résolues par l'exécution.

## Valeur de retour

int - Entity.Flags d'origine. L'entité inconnue/manquante renvoie 0 ; c'est un masque, pas un résultat logique.

## Comportement

- GetObject résout le lien, puis bridge.World.Get lit Entity.Flags sur le flux du jeu. Une valeur nulle peut signifier un objet sans indicateur ou sans modèle ; Exists sépare ces cas. La commande ne demande pas de mise à jour de statut.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Marquez-vous - script direct

**Paramètres et déroulement de l’exécution :**

- Le masque du personnage actuel s'affiche.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

### 2. Indicateurs cibles connus - Fonctionnalité de script

**Paramètres et déroulement de l’exécution :**

- Le test Exists distingue le modèle manquant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. serial manquant - classe de script

**Paramètres et déroulement de l’exécution :**

- Un serial nul ne correspond généralement pas à une entité et renvoie 0.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```
