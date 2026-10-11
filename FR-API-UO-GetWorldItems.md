[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Renvoie un tableau ID d'éléments du monde ou du conteneur sélectionné.

## Paramètres

- `type` - Premier argument de la forme filtrée : graphic/type, -1 ou 0xFFFF - any. Ce n'est pas serial. Sans tous les arguments, un formulaire distinct sans filtrage est utilisé.
- `color` - Teinte ; par défaut - 1, n'importe quelle couleur. 0xFFFF accepte également n'importe quel hue.
- `distance` — Rayon dans les cellules le long de X/Y. Valeur négative ou absence utiliser FindDistance ; 0 signifie la même cellule. Pour un conteneur, c'est la distance jusqu'au conteneur qui est vérifiée, et non son X/Y interne.
- `container` - Par défaut à la terre. ground, numérique 0/1 et leurs chaînes sont rectifiées. backpack, my et numérique -1 sont le contenu direct du sac à dos. Série/chaîne hexadécimale/alias du conteneur - son contenu direct ; self sélectionne les éléments dont le parent est un personnage. Un nom inconnu et un sac à dos manquant donnent un tableau vide, pas un terrain.
- `nearest` — Par défaut false. true trie par distance, puis par numérique serial. Pour un conteneur, la distance pour tous les résultats est la même.
- `maxZ` — Différence de hauteur admissible par rapport à self. Valeur négative ou absence utiliser FindVertical ; 0 nécessite la même hauteur. Dans un conteneur, la hauteur du conteneur lui-même est prise en compte.

## Valeur de retour

Tableau<int> - Éléments serial/ID, pas type, coordonnées ou montant. Un tableau vide sans correspondance. GetWorldItems() renvoie tous les éléments chargés en dehors des conteneurs sans Ignore/range/height ; GetWorldItems(type,...) utilise les filtres répertoriés et Ignore. NPC/joueurs ne sont inclus sous aucune forme.

## Comportement

- Les données déjà téléchargées par le client sont lues. La commande n'ouvre pas le conteneur, ne déplace pas les éléments et ne télécharge pas les objets depuis l'ensemble du serveur.
- Array - tableau avec des indices commençant à 0. Enregistrez-le dans var, vérifiez ArrayLength avant d'y accéder. Des éléments peuvent disparaître du monde après avoir pris un instantané : vérifiez Exists(serial) avant d'agir.
- La photo FindItem/FindCount/GetFoundItems ne change pas. L'équipe n'ouvre pas le conteneur et ne fouille pas les sacs fermés.
- Pour désactiver les restrictions, -1 ne suffit pas : il s'agit de la sélection du paramètre actuel, pas du rayon infini. Spécifiez la distance non négative/maxZ souhaitée ou utilisez le formulaire sans arguments pour tous les éléments de terrain chargés.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Compter tous les éléments de terrain chargés - script direct

**Paramètres et déroulement de l’exécution :**

- Aucun paramètre : formulaire spécial sans filtres.
- Le résultat ne concerne pas tous les éléments de la carte ou du serveur. Ignore ne s'applique pas ici.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Trouvez la pile la plus proche du type et de la couleur souhaités - fonction de script

**Paramètres et déroulement de l’exécution :**

- type=0x0EED — or, couleur=-1 — n'importe lequel ; distance=5, conteneur=ground, le plus proche=true, maxZ=3.
- La première entrée est l'élément non ignorable correspondant le plus proche ; la distance ne vérifie pas les murs et n’assure pas l’accessibilité.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compter le contenu direct du sac à dos - classe de script

**Paramètres et déroulement de l’exécution :**

- N'importe quel type/couleur ; my sélectionne un sac à dos. La distance 20 et la différence Z 255 se réfèrent au conteneur. false préserve l'ordre d'origine.
- Les articles simples sont comptés, pas les unités empilées ni le contenu des sacs imbriqués. Sans sac à dos, un tableau vide est renvoyé.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
