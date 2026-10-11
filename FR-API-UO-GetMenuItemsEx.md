[Українська](API-UO-GetMenuItemsEx) · [Русский](RU-API-UO-GetMenuItemsEx) · [English](EN-API-UO-GetMenuItemsEx) · [Deutsch](DE-API-UO-GetMenuItemsEx) · [Français](FR-API-UO-GetMenuItemsEx) · [Italiano](IT-API-UO-GetMenuItemsEx) · [Español](ES-API-UO-GetMenuItemsEx) · [繁體中文](ZH-TW-API-UO-GetMenuItemsEx) · [日本語](JA-API-UO-GetMenuItemsEx) · [한국어](KO-API-UO-GetMenuItemsEx)

# UO.GetMenuItemsEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

Lit les éléments de l'ancien menu du serveur déjà ouvert.

## Paramètres

- `Caption` — Sous-chaîne du titre de l'ancien menu du serveur ; recherchez OrdinalIgnoreCase. Une ligne vide correspond à n'importe quel en-tête.

## Valeur de retour

Tableau de chaînes. Chaînes graphicHex|hueHex|index|name, par exemple 0x0001|0x0000|1|choice. L'absence d'un menu approprié entraîne un tableau vide.

## Comportement

- Le dernier menu non supprimé avec la sous-chaîne de titre correspondante est sélectionné. La commande n'ouvre pas le menu, ne place pas de crochet et ne sélectionne pas d'élément. Ce n'est pas un menu contextuel ou un aperçu de serveur ordinaire.
- L'ordre correspond aux points du modèle. La liste est un instantané ; les modifications de menu ultérieures ne mettent pas à jour la matrice enregistrée.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Afficher tous les éléments - script direct

**Paramètres et déroulement de l’exécution :**

- Un tableau vide est protégé contre les boucles.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Le premier point est la fonction script

**Paramètres et déroulement de l’exécution :**

- L'index 0 est lu uniquement après vérification de la taille.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Enregistrer l'instantané avant de fermer - Classe de script

**Paramètres et déroulement de l’exécution :**

- La baie reste disponible après l'annulation du menu du serveur.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
