[Українська](API-UO-GetLayer) · [Русский](RU-API-UO-GetLayer) · [English](EN-API-UO-GetLayer) · [Deutsch](DE-API-UO-GetLayer) · [Français](FR-API-UO-GetLayer) · [Italiano](IT-API-UO-GetLayer) · [Español](ES-API-UO-GetLayer) · [繁體中文](ZH-TW-API-UO-GetLayer) · [日本語](JA-API-UO-GetLayer) · [한국어](KO-API-UO-GetLayer)

# UO.GetLayer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

## Paramètres

- `id` — Série d'un objet spécifique ou d'un alias résoluble, tel que "self", "backpack", "lasttarget" ou le nom stocké par AddObject. Le graphique/type n’est pas transmis ici. La forme sans argument utilise self.

## Valeur de retour

string est le nom du calque, tel que "Rhand", "Lhand", "Hat", "Bpack" ou "Mount". Le premier nom canonique du numéro de couche est renvoyé, donc le casque est affiché sous la forme "Hat" et Backpack sous la forme "Bpack". Le calque 0, l'élément inconnu ou self donnent "Invalide". Un nombre inconnu non nul est au format « 0xNN ». Ce n'est pas serial, ni graphic, ni la hauteur Z.

## Comportement

- La commande lit les données locales du client. Il n'envoie pas de cible et ne modifie pas l'objet sur le serveur.
- Le nombre 0 peut être une valeur de données valide. Vérifiez l'absence d'un objet par Exists(serial), et pas seulement par la valeur de sa propriété.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Déterminer le calque d'un objet dans la main droite - script direct

**Paramètres et déroulement de l’exécution :**

- ObjAtLayer("Rhand") sélectionne un élément dans la main droite ; 0 signifie emplacement vide.
- GetLayer reçoit serial de l'élément trouvé et renvoie la chaîne "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Vérifier le nom de la couche du sac à dos - Fonction de script

**Paramètres et déroulement de l’exécution :**

- id="backpack" — serial du sac à dos du personnage actuel.
- Le nom canonique Bpack est coché, pas l'alias Backpack.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Gérer le manque d'équipement - Classe de script

**Paramètres et déroulement de l’exécution :**

- lastobject doit être un véritable alias de l'objet.
- Invalide signifie couche zéro. Cela ne prouve pas en soi que l'article a disparu : l'article dans le sac n'est pas non plus équipé.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
