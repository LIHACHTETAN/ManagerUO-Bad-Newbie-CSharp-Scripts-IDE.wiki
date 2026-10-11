[Українська](API-UO-ExtendedInfo) · [Русский](RU-API-UO-ExtendedInfo) · [English](EN-API-UO-ExtendedInfo) · [Deutsch](DE-API-UO-ExtendedInfo) · [Français](FR-API-UO-ExtendedInfo) · [Italiano](IT-API-UO-ExtendedInfo) · [Español](ES-API-UO-ExtendedInfo) · [繁體中文](ZH-TW-API-UO-ExtendedInfo) · [日本語](JA-API-UO-ExtendedInfo) · [한국어](KO-API-UO-ExtendedInfo)

# UO.ExtendedInfo

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ExtendedInfo();
```

Renvoie quatre champs de la configuration actuelle de la connexion client.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

## Comportement

- L'ordre des champs est fixe. ClientPath et CurrentProfilePath sont des chemins clients. GameServerAddress et GameServerPort lisent les paramètres globaux.GlobalSettings.IP/Port : Il s'agit de l'adresse configurée, sans vérifier la session réelle du peer manager. La liste ne contient pas de mot de passe et ne demande aucune information au serveur. Des valeurs vides sont possibles avant de sélectionner un profil/une connexion.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Champs de sortie - script direct

**Paramètres et déroulement de l’exécution :**

- Le tableau contient des types mixtes, donc Convert.ToString est utilisé.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Imprimer l'adresse et le port - fonction script

**Paramètres et déroulement de l’exécution :**

- Les indices 2 et 3 sont l'adresse et le port.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

### 3. Lire le chemin du profil - Classe de script

**Paramètres et déroulement de l’exécution :**

- Index 1 — CurrentProfilePath, pas ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```
