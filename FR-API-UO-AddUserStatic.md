[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Ajoute une entrée statique personnalisée à l'état du script local. Le numérique graphic est utilisé pour la vérification des obstacles locaux par Pathfinder ; l'objet n'est pas créé sur le serveur. Un appel à deux arguments avec du texte non numéroté préserve les valeurs héritées et n'ajoute pas de statique au pathfinder.

## Paramètres

- `StaticItem` — valeur numérique graphic ou texte hérité.
- `WorldNum` - index de la carte pour enregistrement ou statique locale.
- `graphic` — ID statique de `0` à `65535`.
- `z` — hauteur. Lorsqu'elle est ajoutée à Pathfinder, la valeur est limitée à la plage signée byte.
- `hue` - hue ; une fois ajouté, limité à la plage de `0` à `65535`.
- `map` — index de la carte ; pour le traitement du gestionnaire, la plage est limitée à `0`–`255`.
- `x` — Statistiques personnalisées du monde X ; int. Le gestionnaire accepte les coordonnées dans la carte actuellement chargée.
- `y` — Statistiques personnalisées du monde Y ; int. Le gestionnaire accepte les coordonnées dans la carte actuellement chargée.

## Valeur de retour

Positif ID de l'entrée créée. Pour la forme à six paramètres, `graphic` négatif, `x`, `y` ou `map`, ainsi que `graphic` au-dessus de `65535` donnent `-1`. ID peut être transmis à `UO.UserStaticExists`, `UO.RemoveUserStatic` ou utilisé pour vérifier/supprimer un enregistrement hérité. Le ID renvoyé en lui-même ne confirme pas que le statique sera visible ou appliqué sur le serveur.

## Comportement

- - `UO.AddUserStatic('tree', 0)` - puisque `tree` n'est pas un nombre, enregistre une paire de valeurs d'origine en tant qu'enregistrement hérité dans l'état d'exécution ; Pathfinder ne l'utilise pas.
- Un appel à deux paramètres avec le numérique graphic ajoute la statique de ce graphic aux coordonnées actuelles du personnage, avec les caractères `z` et hue `0`.
- L'appel à six paramètres ajoute une statique avec le graphic donné, les coordonnées, l'altitude, hue et la carte. Pathfinding n'en tient compte que sur la carte active et selon les flags graphic dans les données de la tuile client.

Ces entrées sont locales au client de script : elles ne créent pas d'objet de jeu, ne font pas de requête réseau et ne modifient pas les données de fragment.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Enregistrez la paire en tant que données héritées ; le texte StaticItem ne crée pas d'obstacle au pathfinder. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez la paire en tant que données héritées ; le texte StaticItem ne crée pas d'obstacle au pathfinder.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. Le numérique graphic est ajouté à la position du personnage sur la carte actuelle. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le numérique graphic est ajouté à la position du personnage sur la carte actuelle.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. Ajoutez explicitement le statique local graphic à la position spécifiée et à la carte spécifiée. - cours de script

**Paramètres et déroulement de l’exécution :**

- Ajoutez explicitement le statique local graphic à la position spécifiée et à la carte spécifiée.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
