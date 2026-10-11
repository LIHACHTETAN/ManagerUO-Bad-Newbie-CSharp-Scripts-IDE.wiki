[Українська](API-UO-GetTileLayer) · [Русский](RU-API-UO-GetTileLayer) · [English](EN-API-UO-GetTileLayer) · [Deutsch](DE-API-UO-GetTileLayer) · [Français](FR-API-UO-GetTileLayer) · [Italiano](IT-API-UO-GetTileLayer) · [Español](ES-API-UO-GetTileLayer) · [繁體中文](ZH-TW-API-UO-GetTileLayer) · [日本語](JA-API-UO-GetTileLayer) · [한국어](KO-API-UO-GetTileLayer)

# UO.GetTileLayer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetTileLayer(object? arg0, object? arg1);
```

Lit le numéro de couche d'équipement à partir de l'entrée de données de tuile.

## Paramètres

- `group` - 0 - table des terrains ; 1 — table de graphic statique. L'implémentation considère tout groupe non nul comme une seconde table ; utilisez 0 ou 1.
- `tileId` — Entrées graphiques/type dans les données de tuile, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

## Valeur de retour

int — numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand, 21=Backpack. Pour une couche au sol, une entrée manquante ou une couche nulle, 0 est renvoyé. Ce n'est pas l'ordre de la statique dans une cellule, ni un étage, ni Z.

## Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est le même.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Lire la propriété du statique connu graphic - script direct

**Paramètres et déroulement de l’exécution :**

- group=1 sélectionne les données de tuiles statiques ; tileId=0x0CCA - graphic arbre.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lire la propriété graphic d'un élément trouvé - fonction de script

**Paramètres et déroulement de l’exécution :**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId graphic est transmis, pas l'élément.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lire la propriété du sol sous le personnage - classe scénario

**Paramètres et déroulement de l’exécution :**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 sélectionne les données des tuiles de terrain. Pour GetTileLayer/GetTileHeight le sol donne 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
