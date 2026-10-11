[Українська](API-UO-ObjAtLayerEx) · [Русский](RU-API-UO-ObjAtLayerEx) · [English](EN-API-UO-ObjAtLayerEx) · [Deutsch](DE-API-UO-ObjAtLayerEx) · [Français](FR-API-UO-ObjAtLayerEx) · [Italiano](IT-API-UO-ObjAtLayerEx) · [Español](ES-API-UO-ObjAtLayerEx) · [繁體中文](ZH-TW-API-UO-ObjAtLayerEx) · [日本語](JA-API-UO-ObjAtLayerEx) · [한국어](KO-API-UO-ObjAtLayerEx)

# UO.ObjAtLayerEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

Lit un élément/conteneur dans le calque spécifié pour le caractère chargé spécifié.

## Paramètres

- `LayerType` — Numéro numérique de la couche 1..29. Accepte un entier ou une chaîne numérique, telle que 26 ou "0x1A". Les noms de chaînes Rhand/ShopBuyRestock et les constantes de couche nue ne sont pas convertis en nombres ici. Utilisez un numéro.
- `PlayerID` — Série du personnage/mobile, un nombre, une chaîne hexadécimale ou un nom d'objet résoluble, tel que "self"/"lasttarget". Le Graphique/type de l'article ou le ID du conteneur lui-même ne conviennent pas.

## Valeur de retour

int : serial de l'élément/conteneur sur le calque ou 0 si le calque est vide/inconnu, le numéro est invalide ou il n'y a pas de Mobile chargé. Ce n'est pas bool ou un numéro de couche.

## Comportement

- La lecture est locale, sans objectif, achat, ouverture de conteneur et demande de réseau.
- La plage 1..29 est vérifiée. La conversion d'un paramètre de chaîne inapproprié peut provoquer une erreur ; Un nom de calque arbitraire ne doit pas être transmis à la place d'un numéro.
- Un UO.ObjAtLayer distinct est disponible pour un caractère personnalisé avec un nom de couche de chaîne. Ne confondez pas le calque avec world Z, l'index statique ou la coordonnée Gump.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Recevoir un conteneur de magasin et lister les produits - script direct

**Paramètres et déroulement de l’exécution :**

- LayerType=26; PlayerID=fournisseur ; boutique — conteneur serial. Pour GetContent, la boutique est transmise, pas le numéro de couche.
- Le tableau est indexé de 0 à la longueur moins 1. Chaque élément est serial. Un tableau vide signifie qu’aucun élément immédiat n’est chargé ; l'achat n'est pas honoré.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Sélectionnez les biens du graphic souhaité et comptez les unités - fonction de script

**Paramètres et déroulement de l’exécution :**

- wantedType est graphic et l'élément est ID d'un élément individuel. les piles comptent les enregistrements/piles ; unités ajoute le nombre qu'elles contiennent.
- Il s'agit d'un relevé de la quantité déjà reçue et non du solde garanti par un prochain achat. Il n'y a pas de prix spécifié ici.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Comparez trois couches de magasin via une procédure complète - classe de script

**Paramètres et déroulement de l’exécution :**

- ShowVendorLayer est déclaré dans son intégralité. fournisseur - ID NPC, layerNumber - 26/27/28, légende - signature uniquement.
- Les conteneurs peuvent être inconnus du client. 0 est coché avant GetContent : un GetContent(0) explicite reviendrait à demander des objets au sol, ce qui n'est pas obligatoire ici.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
