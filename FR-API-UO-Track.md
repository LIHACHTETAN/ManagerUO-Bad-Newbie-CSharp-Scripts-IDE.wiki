[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Crée ou supprime une flèche locale vers les coordonnées. Aide à marquer le lieu de retour. Ne déclenche pas la compétence Pistage, ne recherche pas de créatures et ne déplace pas le personnage.

## Paramètres

- `flag` — 0 — supprime la flèche locale ; tout autre tout - spectacle. UO.Track() et UO.Track(1) le placent dans le X/Y actuel du personnage. UO.Track(1, x, y) le place au point indiqué ; UO.Track(0, x, y) ignore les coordonnées. La forme à deux paramètres n'est pas incluse dans le API enregistré.
- `flagRaw` — 0 — supprime la flèche locale ; tout autre tout - spectacle. UO.Track() et UO.Track(1) le placent dans le X/Y actuel du personnage. UO.Track(1, x, y) le place au point indiqué ; UO.Track(0, x, y) ignore les coordonnées. La forme à deux paramètres n'est pas incluse dans le API enregistré.
- `x` — Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.
- `y` — Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.

## Valeur de retour

void - aucune valeur ; la commande ne renvoie pas de succès de déplacement ou bool. Seul le jeton local est modifié.

## Comportement

- Les flèches du serveur et locales sont stockées séparément. Track(0) ne supprime pas la flèche du serveur. Sans graphique, le marqueur est enregistré et apparaît à l'ouverture de la fenêtre. La fermeture de la fenêtre de jeu ne supprime pas les marqueurs ; rompre la connexion les efface. Le serveur peut déplacer ou supprimer sa flèche. Les coordonnées ne prouvent pas que l'objectif est réalisable.
- Coordonnées des cellules sur la carte actuelle, pas les pixels de la fenêtre. Le Z et le numéro de carte ne sont pas acceptés. Sélectionnez un point existant sur votre carte ; l'équipe ne vérifie pas le terrain, ne trace pas d'itinéraire ou ne suit pas une cible en mouvement.
- 0 — supprime la flèche locale ; tout autre tout - spectacle. UO.Track() et UO.Track(1) le placent dans le X/Y actuel du personnage. UO.Track(1, x, y) le place au point indiqué ; UO.Track(0, x, y) ignore les coordonnées. La forme à deux paramètres n'est pas incluse dans le API enregistré.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Application directe - script direct

**Paramètres et déroulement de l’exécution :**

- UO.Track() mémorise le point actuel : après avoir quitté, la flèche pointe vers l'arrière. Le point n'est pas mis à jour automatiquement suivant le caractère.

```csharp
UO.Track();
```

### 2. Condition de jeu - fonction scénario

**Paramètres et déroulement de l’exécution :**

- Affiche une flèche locale vers 1450,1690 sur la carte actuelle. Si vous êtes déjà dans un carré, Track(0) le supprime. Remplacez vos coordonnées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- La fonction MarkIfDistant utilise les mêmes X/Y et distance : si la cible est plus loin que deux cellules, elle met une flèche, sinon elle la supprime. La fonction entière est présentée ci-dessous ; il n’y a aucun mouvement ni attente de réussite ici.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
