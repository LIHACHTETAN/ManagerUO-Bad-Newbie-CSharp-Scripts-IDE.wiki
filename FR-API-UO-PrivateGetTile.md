[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Recherche le premier graphic dans la plage donnée dans la cellule locale.

## Paramètres

- `x` — int coordonnées mondiales de la carte actuelle.
- `y` — int coordonnées mondiales de la carte actuelle.
- `unknown` — L'ancien paramètre int est conservé dans la syntaxe, mais le pont ne l'utilise pas.
- `minTile` - int limites inclusives graphic. L'ordre ne change pas automatiquement ; minTile>maxTile ne correspond pas.
- `maxTile` - int limites inclusives graphic. L'ordre ne change pas automatiquement ; minTile>maxTile ne correspond pas.

## Valeur de retour

string "0xXXXX" du premier graphic correspondant ; "0x0000" - aucune correspondance ou carte non chargée. Le réel graphic=0 a également cette représentation.

## Comportement

- PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Seul Statique ne filtre pas et ne prend pas en compte hue/hauteur.
- Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Le gardien d'une carte manquante renvoie la sentinelle précédente sans match.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Recherche le premier graphic dans la plage donnée dans la cellule locale.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- PrivateGetTile parcourt la chaîne TNext de tous les objets de cellule dans l'ordre de la carte et compare graphic>=minTile && graphic<=maxTile. Seul Statique ne filtre pas et ne prend pas en compte hue/hauteur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Aucune demande Pathfinder/serveur. Pour une géométrie structurée précise, utilisez GetWorldCell/ReadStaticsXY. Le gardien d'une carte manquante renvoie la sentinelle précédente sans match.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
