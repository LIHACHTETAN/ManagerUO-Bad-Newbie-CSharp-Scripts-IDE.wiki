[Українська](API-UO-DeleteObject) · [Русский](RU-API-UO-DeleteObject) · [English](EN-API-UO-DeleteObject) · [Deutsch](DE-API-UO-DeleteObject) · [Français](FR-API-UO-DeleteObject) · [Italiano](IT-API-UO-DeleteObject) · [Español](ES-API-UO-DeleteObject) · [繁體中文](ZH-TW-API-UO-DeleteObject) · [日本語](JA-API-UO-DeleteObject) · [한국어](KO-API-UO-DeleteObject)

# UO.DeleteObject

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.DeleteObject(object? arg0);
```

Supprime le nom de l'objet stocké de la table d'exécution.

## Paramètres

- `name` - Nom string dans la table Objets ; Seule cette entrée est supprimée.

## Valeur de retour

void - aucune valeur de retour.

## Comportement

- Lorsqu'un nom est trouvé, supprime l'entrée et imprime une confirmation ; S'il n'y a pas de nom, il imprime le message introuvable. L'objet serveur et son contenu ne sont pas supprimés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Supprimer le nom créé - script direct

**Paramètres et déroulement de l’exécution :**

- Seule la connexion temporaire avec le serial du personnage est supprimée.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

### 2. Nom manquant – Fonction de script

**Paramètres et déroulement de l’exécution :**

- Un nom manquant provoque un message de diagnostic.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

### 3. Nom du magasin dans la variable - classe de script

**Paramètres et déroulement de l’exécution :**

- La variable string spécifie l'entrée exacte à supprimer.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```
