[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Demande la direction et la vitesse du bateau.

## Paramètres

- `Direction` - int, les bits 3 faibles spécifient la direction 0..7 : N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, limité à 0..255 et réduit à byte ; 0—demande d'arrêt. Code de protocole, pas vitesse en cellules/seconde.

## Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.
- Ne déplace pas le personnage via Pathfinder, n'attend pas une étape et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande la direction et la vitesse du bateau.

```csharp
UO.MoveBoat(0, 1);
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- Bridge.MoveBoat appelle BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). Le bateau actuel et les droits de contrôle sont déterminés par le client/serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Ne déplace pas le personnage via Pathfinder, n'attend pas une étape et ne renvoie pas les coordonnées du bateau. Le serveur peut rejeter la demande.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
