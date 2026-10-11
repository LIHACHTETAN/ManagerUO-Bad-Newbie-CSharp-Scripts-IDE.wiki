[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Enregistre une sélection unique d’un élément de menu contextuel.

## Paramètres

- `MenuID` — Série de l'objet menu, réduit à uint ; 0 s'adapte à n'importe quel serial. Ce n'est pas du serveur Gump ID.
- `EntryNumber` — Indice de point zéro ; une valeur négative désactive le hook de contexte en attente. 0..GetArrayLength(UO.GetContextMenu())-1.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un menu contextuel correspondant existant.
- Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Enregistre une sélection unique d’un élément de menu contextuel.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge transmet les données à _manager.SetContextMenuHook, où _contextMenuSerial/_contextMenuEntry est stocké. Le gestionnaire ProcessMenuHooks attend un menu contextuel correspondant existant.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Si SelectYokoItem réussit, les champs sont effacés en 0/-1. Le menu n'est pas demandé par ce setter : utilisez RequestContextMenu seul. L'appel lui-même ne bloque ni ne confirme l'action du serveur.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
