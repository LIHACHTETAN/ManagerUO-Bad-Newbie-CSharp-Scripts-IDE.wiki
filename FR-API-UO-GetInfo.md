[Українська](API-UO-GetInfo) · [Русский](RU-API-UO-GetInfo) · [English](EN-API-UO-GetInfo) · [Deutsch](DE-API-UO-GetInfo) · [Français](FR-API-UO-GetInfo) · [Italiano](IT-API-UO-GetInfo) · [Español](ES-API-UO-GetInfo) · [繁體中文](ZH-TW-API-UO-GetInfo) · [日本語](JA-API-UO-GetInfo) · [한국어](KO-API-UO-GetInfo)

# UO.GetInfo

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetInfo(object? arg0);
```

Renvoie le nom du caractère uniquement pour le sélecteur de caractère exact.

## Paramètres

- `arg` - string. La valeur exacte sensible à la casse des appels de caractères GetName("self"); toute autre valeur n'est pas reconnue.

## Valeur de retour

string — le nom de votre personnage pour le caractère ; chaîne littérale UNKNOWN pour tous les autres arguments. S'il n'y a aucun caractère, le nom peut être vide.

## Comportement

- La comparaison StringComparison.Ordinal est sensible à la casse. Seul le sélecteur de caractères est pris en charge. La commande n'effectue pas de requêtes réseau : elle lit le nom à partir du modèle de caractère local. La fenêtre FillInfoWindow est contrôlée séparément.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Nom du personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Le caractère littéral exact se lit self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

### 2. Autre cas - Fonction de script

**Paramètres et déroulement de l’exécution :**

- Le caractère ne correspond pas et renvoie UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

### 3. Sélecteur inconnu - classe de script

**Paramètres et déroulement de l’exécution :**

- Le profil n’est pas pris en charge par cette implémentation.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```
