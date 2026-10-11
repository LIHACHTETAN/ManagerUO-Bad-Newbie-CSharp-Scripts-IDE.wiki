[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Recherche les objets du monde chargés sur une tuile X/Y exacte de la carte actuelle.

## Paramètres

- `X` — coordonnée mondiale horizontale, int 0..65535. Obligatoire; ce ne sont pas des pixels de fenêtre de conteneur.
- `Y` — coordonnée mondiale verticale, int 0..65535. Requis. Il n'y a pas de paramètres Z, map, type ou rayon supplémentaires.

## Valeur de retour

int - serial le premier élément correspondant dans la liste de résultats de ce client. 0 : aucune correspondance, caractère manquant/supprimé ou coordonnées en dehors de 0..65535. Il s'agit du ID de l'objet, pas du type, de la quantité ou du bool. Tous les bits 32 sont sauvegardés ; vérifiez != 0, pas == true et pas > 0. Le même ID est écrit dans FindItem().

## Comportement

- Vérifie les objets non supprimés au sol et sur mobile, y compris le personnage lui-même sur cette cellule. Le contenu des conteneurs et des objets portés est exclu : leurs X/Y ne peuvent pas être considérés comme des coordonnées mondiales. Les séries sont exclues de la liste Ignore.
- Toutes les hauteurs Z à X/Y donnés conviennent. FindDistance et FindVertical ne limitent pas cette recherche à la cellule exacte. Seuls les objets chargés du monde actuel sont visibles ; Les cartes paysagères, statiques et autres ne se chargent pas. Les paquets ne sont pas envoyés, la cible n'est pas ouverte, les éléments ne sont pas déplacés.
- Chaque appel efface d'abord la recherche précédente. FindCount() compte les objets, FindFullQuantity() additionne les unités dans les piles (Mobile en ajoute une), GetFoundItems() renvoie celles trouvées serial. L'élément est recherché en premier, puis Mobile ; au sein des collections, l’ordre d’énumération actuel s’applique. Enregistrez la liste pour la prochaine recherche qui remplacera les résultats.
- L'ordre de sélection et les filtres ci-dessus décrivent l'implémentation de ce client.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Obtenez un ID - script direct

**Paramètres et déroulement de l’exécution :**

- 1445 et 1690 sont des exemples de X/Y du monde : remplacez-les par votre cellule. id enregistre un serial ; HEX le produit en hexadécimal. != 0 vérifie la présence du résultat, pas la quantité.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Afficher tous les objets sur un carré de caractère - fonction de script

**Paramètres et déroulement de l’exécution :**

- x/y sont lus à partir du caractère ; ids enregistre la liste des recherches en cours. Chaque identifiant représente un objet, y compris la pile entière. GetType(id) lit graphic/body. Les éléments ne sont ni sélectionnés ni utilisés.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Fonction complète CountGraphicAt - classe de script

**Paramètres et déroulement de l’exécution :**

- CountGraphicAt(x, y, graphic) recherche une cellule une fois, parcourt le ID enregistré et compte les objets avec les graphiques souhaités. graphic=0x0EED – or. Le nombre d'objets/piles est renvoyé, pas la somme des uns et non true/false ; une pile en fait une. La fonction est complètement définie après Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
