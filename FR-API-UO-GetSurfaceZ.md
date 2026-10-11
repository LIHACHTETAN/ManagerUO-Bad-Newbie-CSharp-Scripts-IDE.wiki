[Українська](API-UO-GetSurfaceZ) · [Русский](RU-API-UO-GetSurfaceZ) · [English](EN-API-UO-GetSurfaceZ) · [Deutsch](DE-API-UO-GetSurfaceZ) · [Français](FR-API-UO-GetSurfaceZ) · [Italiano](IT-API-UO-GetSurfaceZ) · [Español](ES-API-UO-GetSurfaceZ) · [繁體中文](ZH-TW-API-UO-GetSurfaceZ) · [日本語](JA-API-UO-GetSurfaceZ) · [한국어](KO-API-UO-GetSurfaceZ)

# UO.GetSurfaceZ

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

Lit la hauteur moyenne de la surface du sol dans une cellule.

## Paramètres

- `X` — Coordonnée mondiale X de la cellule de la carte actuelle, pas la position dans le Gump.
- `Y` — Coordonnée mondiale Y de la cellule actuelle de la carte.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.

## Valeur de retour

int — Land.AverageZ, y compris la hauteur négative et 0. S'il n'y a pas de carte/sol ou une incompatibilité de carte, 0 est renvoyé, donc cette valeur ne distingue pas les données manquantes de la vraie hauteur 0. Ce n'est pas bool, le sol ou la hauteur du statique le plus proche.

## Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Taille moyenne sous caractère - écriture directe

**Paramètres et déroulement de l’exécution :**

- Les trois paramètres concernent la cellule actuelle de la carte. z est une hauteur numérique et non le résultat d'un mouvement.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

### 2. Vérifier la disponibilité du terrain avant de lire - fonction script

**Paramètres et déroulement de l’exécution :**

- GetMapCell est nécessaire pour distinguer les données manquantes de la hauteur 0. La carte peut encore changer entre deux appels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Afficher le changement de hauteur moyenne vers l'est - Classe de scénario

**Paramètres et déroulement de l’exécution :**

- La différence montre la pente de la terre. Cet exemple ne déplace rien et ne calcule pas l'itinéraire.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
