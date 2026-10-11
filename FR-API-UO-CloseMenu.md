[Українська](API-UO-CloseMenu) · [Русский](RU-API-UO-CloseMenu) · [English](EN-API-UO-CloseMenu) · [Deutsch](DE-API-UO-CloseMenu) · [Français](FR-API-UO-CloseMenu) · [Italiano](IT-API-UO-CloseMenu) · [Español](ES-API-UO-CloseMenu) · [繁體中文](ZH-TW-API-UO-CloseMenu) · [日本語](JA-API-UO-CloseMenu) · [한국어](KO-API-UO-CloseMenu)

# UO.CloseMenu

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.CloseMenu();
```

Annule tous les anciens menus actifs du serveur via CancelForYoko.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Parcourt l'instantané ServerMenus et supprime chaque modèle. Ne supprime pas les crochets de menu automatiques et ne ferme pas les fenêtres de Gump/interface arbitraires.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Annuler les menus ouverts - script direct

**Paramètres et déroulement de l’exécution :**

- L'annulation s'applique aux anciens menus MenuGump/serveur.

```csharp
UO.CloseMenu();
```

### 2. Supprimer les hooks et annuler le menu - fonction de script

**Paramètres et déroulement de l’exécution :**

- La sélection automatique et l'ouverture des menus sont gérées par des commandes distinctes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

### 3. Annuler après l'affichage - Classe de script

**Paramètres et déroulement de l’exécution :**

- Un instantané de la liste est enregistré dans les éléments même après l'annulation du menu.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
