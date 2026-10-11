[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.GetShopList();
```

Lit les produits de la dernière offre active du vendeur NPC. Vous permet de vérifier le type, la quantité et le prix avant d'acheter ou de vendre.

## Paramètres

Il n'y a pas de paramètres.

## Valeur de retour

Tableau de string — tableau de chaînes, indices de 0. Chaque ligne : serial|graphic|hue|montant|prix|nom. Série - ID position spécifique, graphic - type, hue - couleur ; les trois premiers champs sont écrits au format 0x. Montant — unités disponibles moins la traite dans la fenêtre, prix — prix d'une unité, nom — nom. Ce n'est pas une liste serial ni une liste bool. S'il n'y a pas d'offre, le tableau est vide. Le nom peut contenir | : les cinq premiers délimiteurs définissent les champs, le reste est le nom.

## Comportement

- Tout d'abord, comme une action de jeu normale, ouvrez un achat ou une vente à partir du NPC souhaité et attendez que le serveur propose. Ces équipes elles-mêmes ne recherchent pas de vendeur, n'ouvrent pas de commerce, ne fixent pas de prix pour un vendeur personnel et ne transfèrent pas d'objets entre les coffres. ID du vendeur n'est pas passé en paramètre : en cas de plusieurs offres, la dernière est utilisée.
- Dans le manager, l'offre est stockée dans la session de jeu. La fermeture du client graphique enregistre la proposition et le brouillon, son ouverture restaure la fenêtre. Fermer le magasin lui-même, répondre, fermer le serveur ou déconnecter la connexion supprime l'offre. Autobuy/autosell Bad Newbie peut le traiter avant le script.
- La lecture n'envoie pas de requêtes au serveur. Il s'agit d'un instantané de l'approvisionnement déjà reçu, et non d'une garantie du stock actuel de NPC. Le champ de quantité reflète les unités, pas le nombre de lignes/piles. ArrayLength(lignes) compte les positions. Les prix ici se lisent GetShopList ; SendShopReply n'accepte pas le prix.
- La liste explicite remplace le brouillon et n'y est pas ajoutée. Répéter un serial additionne la quantité ; le total est limité par la quantité totale de l'article dans l'offre. Inconnu serial, quantité incorrecte ou non positive rejette l'intégralité de la réponse avant de la soumettre, enregistrant l'offre. S'il n'y a pas de phrase, SendShopReply signale une erreur. La ligne "0" n'est pas une commande d'annulation ; utiliser "".

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Analyser la première position - script direct

**Paramètres et déroulement de l’exécution :**

- GetWord utilise l'index de 0 : 0 - serial, 1 - graphic, 2 - hue, 3 - quantité, 4 - prix. Avant les lignes[0], la longueur du tableau est vérifiée.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Achetez jusqu'à dix bandages à un prix limité - fonction script

**Paramètres et déroulement de l’exécution :**

- Pour l'offre d'ACHAT pré-ouverte uniquement. 0x0E21 — bandages, 5 — prix unitaire maximum, 10 — quantité requise. La première position appropriée est prise ; exact serial est lu à partir de la phrase. Le code ne démarre pas l'achat lui-même.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. Calculer le stock disponible du type sélectionné - classe de scénario

**Paramètres et déroulement de l’exécution :**

- La fonction auxiliaire est donnée dans son intégralité : elle additionne le champ montant de toutes les positions du type spécifié. Si la clause est vide, renvoie 0 ; il s'agit du nombre d'unités disponibles, et non du nombre d'animaux ou d'objets sur le personnage.

## Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
