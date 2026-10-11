[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Affiche des informations sur l'objet terrestre/statique de la carte actuelle.

## Paramètres

- `x` — Coordonnée mondiale X. Sous forme à un argument, Y est extrait du caractère.
- `y` — Coordonnée mondiale Y. Deux arguments spécifient X/Y ; Cette commande n'a pas de paramètres Z ou map.

## Valeur de retour

void - aucune valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

## Comportement

- Une commande interactive sans arguments ouvre la portée de ground/static ; La sélection d'élément ou de personnage est rejetée. La vignette sélectionnée est affichée dans la fenêtre et le journal.
- Un script normal sans argument lit le X/Y du personnage sans portée. Les formes de coordonnées recherchent spécifiquement le Land de la cellule spécifiée : elles ne sélectionnent pas de calque Z statique.
- En mode commande, le terrain trouvé est également affiché dans la fenêtre. Dans un script normal, les informations sont consignées dans le journal. Pour lire des enregistrements statiques dans un tableau, utilisez GetStaticTileData/GetWorldCell.
- La carte doit être chargée. S'il n'y a pas de terrain, aucun objet n'est retourné - un message s'affiche.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Le sol sous le personnage - script direct

**Paramètres et déroulement de l’exécution :**

- Il n’y a pas d’arguments ; dans la procédure, X/Y est extrait du personnage.
- Il s'agit d'une sortie d'informations, pas d'un numéro de tableau ou de couche.

```csharp
UO.InfoTile();
```

### 2. Une cellule donnée est une fonction de script

**Paramètres et déroulement de l’exécution :**

- x=1445, y=1690 — cellule de la carte actuelle.
- La commande décrit le sol de cette cellule ; pour un objet statique, vous avez besoin d'une sélection interactive ou de API lire statique.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Cellule voisine le long de X - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Seul x est transmis ; Y reste la coordonnée du personnage.
- La hauteur et la carte ne sont pas spécifiées comme arguments.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
