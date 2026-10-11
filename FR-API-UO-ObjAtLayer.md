[Українська](API-UO-ObjAtLayer) · [Русский](RU-API-UO-ObjAtLayer) · [English](EN-API-UO-ObjAtLayer) · [Deutsch](DE-API-UO-ObjAtLayer) · [Français](FR-API-UO-ObjAtLayer) · [Italiano](IT-API-UO-ObjAtLayer) · [Español](ES-API-UO-ObjAtLayer) · [繁體中文](ZH-TW-API-UO-ObjAtLayer) · [日本語](JA-API-UO-ObjAtLayer) · [한국어](KO-API-UO-ObjAtLayer)

# UO.ObjAtLayer

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

Trouve un élément sur la couche spécifiée de l'équipement de votre propre personnage.

## Paramètres

- `layer` — Un argument obligatoire : le numéro de couche 1..29 ou un nom de chaîne dans la liste ci-dessous. Le numéro 0 et le nom Invalid donnent 0. La casse et les espaces de fin du nom sont ignorés. Un nom de chaîne inconnu provoque une erreur de script ; la chaîne numérique "1" ne remplace pas le nombre 1.
- `LayerType` — Un argument obligatoire : le numéro de couche 1..29 ou un nom de chaîne dans la liste ci-dessous. Le numéro 0 et le nom Invalid donnent 0. La casse et les espaces de fin du nom sont ignorés. Un nom de chaîne inconnu provoque une erreur de script ; la chaîne numérique "1" ne remplace pas le nombre 1.

## Valeur de retour

La forme numérique renvoie int - serial pour l'élément, ou 0 pour une couche vide/invalide. La forme chaîne renvoie string de la forme "0x40001001" si l'élément est trouvé, sinon int 0. Il s'agit du ID de l'article, pas du numéro de couche, du graphic/type ou de la quantité. Métadonnées object ? La forme de chaîne reflète deux types de résultats possibles.

## Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Les données de l'équipement self sont vérifiées. L’équipe n’ouvre pas le sac, n’enfile pas l’article et n’envoie pas de demande d’inspection.
- Les nombres en dehors de 1..29 donnent 0 sans conversion modulo 256 ; par exemple, 257 ne peut pas sélectionner la main droite.
- Toutes les couches numériques et noms de chaînes pris en charge :
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Élément dans la main droite par nom de calque - script direct

**Paramètres et déroulement de l’exécution :**

- Rhand sélectionne le calque 1. En cas de succès, la main est une chaîne hexadécimale ; en cas d'absence, le numéro 0.
- Convert.ToString vous permet de générer les deux types possibles. Le résultat ne peut pas être considéré comme le graphic de l'arme.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Propriétés des couches numériques et des éléments - fonction de script

**Paramètres et déroulement de l’exécution :**

- Le nombre 2 sélectionne TwoHanded. Ce formulaire renvoie toujours int.
- Exists vérifie que l'élément est disponible pour lire ses propriétés. GetGraphic renvoie un type distinct.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Récupérez le sac à dos et recherchez la couche invalide - classe de script

**Paramètres et déroulement de l’exécution :**

- 21—couche Backpack ; Le résultat 0 est possible avant le chargement de l'équipement.
- 257 est en dehors de la liste et donne toujours 0. Il ne s'agit pas d'une désignation alternative pour la couche 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```
