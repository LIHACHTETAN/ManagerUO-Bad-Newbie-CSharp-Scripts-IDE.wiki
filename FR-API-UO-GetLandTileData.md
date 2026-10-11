[Українська](API-UO-GetLandTileData) · [Русский](RU-API-UO-GetLandTileData) · [English](EN-API-UO-GetLandTileData) · [Deutsch](DE-API-UO-GetLandTileData) · [Français](FR-API-UO-GetLandTileData) · [Italiano](IT-API-UO-GetLandTileData) · [Español](ES-API-UO-GetLandTileData) · [繁體中文](ZH-TW-API-UO-GetLandTileData) · [日本語](JA-API-UO-GetLandTileData) · [한국어](KO-API-UO-GetLandTileData)

# UO.GetLandTileData

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Lit l'enregistrement de référence foncière étendu à partir des données de tuiles.

## Paramètres

- `Tile` est une entrée Graphique/type, pas serial et pas un index dans une cellule. La table des terrains est choisie par le nom de l'équipe lui-même.

## Valeur de retour

Tableau de champs 7 pour un graphic valide. Tous les champs int sauf nom (string) :

- `[0] graphic` — Enregistrements graphic/type.
- `[1] flags` — bits d'indicateur 32 d'ordre inférieur.
- `[2] name` - nom de Tiledata (string).
- `[3] texId` - ID textures de sol.
- `[4] wet` — 1 si humide est installé, sinon 0.
- `[5] impassable` — 1 si infranchissable, sinon 0.
- `[6] noDiagonal` — 1 si noDiagonal, sinon 0.

Pour un graphic invalide, il n'y a pas de propriétés de référence : un court tableau `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les propriétés. Ce n'est pas un enregistrement Pascal ou une liste d'objets.

## Comportement

- La commande lit les données des tuiles et ne nécessite aucun élément avec ce graphic dans le monde. Les indicateurs décrivent la ressource ; le résultat ne remplace pas une vérification complète de l'itinéraire.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire le nom de l'entrée - script direct

**Paramètres et déroulement de l’exécution :**

- Tile est le graphic numérique de la table sélectionnée.
- data[2] contient le nom. La vérification de la longueur sépare une entrée complète d'une entrée courte d'un graphic invalide.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Vérifier l'indicateur booléen individuel - Fonction de script

**Paramètres et déroulement de l’exécution :**

- data[5] est un champ infranchissable distinct : 1 (condition remplie), 0 (condition non remplie).
- Ce test ne prend pas en compte les autres objets de la cellule ni les capacités du personnage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Imprimer graphic et le masque de drapeau général - classe de script

**Paramètres et déroulement de l’exécution :**

- data[0] répète le graphic transmis, data[1] est un masque de drapeau général.
- Le masque peut contenir plusieurs bits à la fois ; sa valeur numérique n'est pas serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
