[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Ferme le serveur Gump sélectionné via un résolveur compatible CloseSimpleGump.

## Paramètres

- `gumpId` - Facultatif int/valeur numérique. Le résolveur recherche d'abord un serveur/local correspondant serial, puis l'index gump du serveur. Sans argument, -1 est passé et le dernier gump est sélectionné.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Un argument nommé gumpId ne garantit pas de rechercher uniquement ID. CloseGumpUnsafe pour le serveur Gump envoie le bouton 0, puis supprime la fenêtre locale. Si Gump n'est pas trouvé, il n'y a aucune action. Ce n'est pas CancelMenu, et cela n'efface pas non plus le WaitGump en attente.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Fermer le dernier Gump - script direct

**Paramètres et déroulement de l’exécution :**

- Le formulaire sans argument sélectionne le dernier Gump de serveur disponible.

```csharp
UO.CancelGump();
```

### 2. Fermez Gump par ID connu - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le ID réel du premier gum est utilisé ; la liste peut changer entre les appels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Dernier index explicite - classe de script

**Paramètres et déroulement de l’exécution :**

- La valeur -1 sélectionne explicitement le dernier gump dans le résolveur.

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
        UO.CancelGump(-1);
        return null;
    }
}
```
