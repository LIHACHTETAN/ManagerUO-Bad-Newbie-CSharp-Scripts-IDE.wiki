[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Calcule la hauteur estimée de la prochaine marche dans la direction spécifiée.

## Paramètres

- `CurrX` — Monde initial X, généralement UO.GetX().
- `CurrY` — Monde initial Y, généralement UO.GetY().
- `DestX` — Destination X. Pour vérifier une étape spécifique, passez une cellule adjacente.
- `DestY` — Destination Y ; avec DestX, il définit la direction d'une étape plutôt que l'itinéraire complet.
- `WorldNum` — Numéro de carte/facette ; utilisez UO.WorldNum(). Seule la carte actuellement chargée est lue.
- `CurrZ` — Hauteur initiale Z, généralement UO.GetZ() ; le calcul géométrique utilise la plage -128..127.

## Valeur de retour

int — Z calculé de l'étape suivante ; 0 et les nombres négatifs sont des hauteurs valides. Lorsqu'un personnage ou une autre carte 0 est désactivé. La méthode renvoie le composant Z de la vérification même en cas d'échec ; le numéro lui-même ne constitue pas une confirmation de passage. Pour le drapeau et la hauteur ensemble, utilisez IsWorldCellPassable et lisez [0]/[1].

## Comportement

- La commande lit la carte locale et ne déclenche ni mouvement ni cible. Une cellule en dehors de la taille de la carte n'est pas remplacée par une cellule dans une colonne adjacente.
- La hauteur de Z, graphic/type, la couleur de hue, les drapeaux et la couche d'équipement ont des significations différentes. Null graphic ou Z=0 peuvent être des données valides ; vérifiez le formulaire de résultat.
- Le calcul ne fait pas un pas et n’ouvre pas la porte. Il vérifie la géométrie locale ; le serveur peut rejeter le mouvement réel. Si le pont ne renvoie pas Z, CurrZ est utilisé.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Découvrez la hauteur estimée de la marche est - script direct

**Paramètres et déroulement de l’exécution :**

- Six paramètres : original X/Y, adjacent X/Y, carte et original Z. nextZ est la hauteur, pas true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Voyage séparé de l'altitude réelle 0 - fonction script

**Paramètres et déroulement de l’exécution :**

- L'appel est effectué uniquement lorsqu'il existe une connexion connue. Entre la vérification et la lecture, la connexion peut être perdue ; Z=0 n'est toujours pas un code de réussite.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vérifier l'étape suivante à partir de la hauteur actuelle - classe de script

**Paramètres et déroulement de l’exécution :**

- Les coordonnées des cellules source et cible sont transmises séparément. Le résultat est la hauteur attendue, même en cas d'obstruction ; le drapeau de passe donne séparément IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
