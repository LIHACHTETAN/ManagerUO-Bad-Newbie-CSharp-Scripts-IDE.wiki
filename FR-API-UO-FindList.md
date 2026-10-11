[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Recherche des éléments téléchargés ou des mobiles sur plusieurs type/hue. Renvoie le premier serial sous forme de chaîne et stocke l'intégralité du résultat ordonné pour FindItem, FindCount et GetFoundItems.

## Paramètres

- `list` — Nom de l'ensemble non vide AddFindList ; ou un tableau plat de chiffres type ; ou une chaîne de types délimités par |, virgule, point-virgule ou espace, comme "0x0EED|0x0F7A". Les types tableau/chaîne utilisent n’importe quel hue. Les paires [type,hue] au sein d'un tableau ne sont pas prises en charge ; pour hue, créez un ensemble nommé. L'ordre des entrées détermine la priorité. Graphique/type de l'article soit body mobile plutôt que son serial. Généralement int 0..65535, y compris 0x0EED ; -1 ou 0xFFFF signifie n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés.
- `container` — Par défaut -1 : éléments dont le conteneur racine est un personnage (y compris les sacs et équipements imbriqués). "my" = -1. ground, "ground", UO.Ground(), numérique 0 ou 1 sélectionnent le monde : éléments au sol et mobiles, sauf self. "backpack" ou serial du conteneur >1 recherche uniquement le contenu direct, sans récursion. L'alias de l'objet se résout en serial ; un alias incorrect peut donner 0, alors vérifiez-le avec GetSerial à l'avance.
- `distance` — Rayon non négatif des cellules par max(abs(dx),abs(dy)); diagonale - une cellule. Valable pour la recherche ground ; le contenu direct du conteneur n'est pas limité par la distance. Par défaut et avec un argument négatif, UO.FindDistance() est pris. 0 - le même X/Y.
- `notoriety` — Par défaut - 1, n'importe quel code. Un seul numéro, la chaîne "5|6" ou un tableau plat de chiffres précise les codes mobiles autorisés ; Avec ce filtre, les éléments sont exclus. Codes : 0 inconnu, 1 innocent, 2 allié, 3 gris, 4 criminel, 5 ennemi, 6 meurtrier, 7 invulnérable ; le sens de la relation est déterminé par le serveur. Un masque vide /any/-1 sans codes spécifiques n'est pas limitatif. Lors du mélange de caractères génériques et de codes, les codes spécifiques restent une limitation. Les jetons non numériques sont ignorés à côté des jetons valides ; un masque composé uniquement de jetons erronés ne trouve rien.
- `nearest` — Par défaut false. false/0 : liste la priorité d'entrée en premier, puis la priorité inférieure serial. true/1 : Distance d'abord, puis priorité à l'enregistrement, puis serial. Il s'agit d'une commande, pas d'un filtre supplémentaire.
- `maxZ` — Différence absolue acceptable entre Z et le caractère inclus. L'argument par défaut ou négatif est UO.FindVertical() ; 0 n'autorise que le même Z. Pour un conteneur serial explicite >1, prenez Z du conteneur chargé (s'il n'y en a pas, Z choses) ; pour les autres modes - candidat Z. Les coordonnées d'un objet dans Gump ne correspondent pas à la hauteur du monde.
- `includeIgnored` — Par défaut false : serial de Ignore de ce runtime sont exclus. true/1 les inclut uniquement dans cette recherche et n'efface pas Ignore.

## Valeur de retour

string : hex-serial du premier résultat (par exemple "0x40000011") ou la chaîne vide "" s'il n'y a pas de correspondance. Il s'agit de ID, pas de type, de quantité et non de bool : vérifiez le résultat != "", pas le résultat == true. Avec une requête normale non vide, FindItem stocke le même numéro ID, FindCount() - le nombre d'objets distincts, GetFoundItems() - un tableau de leurs serial numériques.

## Comportement

- arguments de position 1 à 7 ; Vous ne pouvez sauter que la queue. Pour spécifier maxZ, transmettez explicitement les arguments précédents. La recherche est synchrone en fonction de l'état chargé localement : n'ouvre pas le conteneur, ne charge pas le contenu, ne vérifie pas la ligne de vue/disponibilité et n'attaque pas.
- Chaque objet est inclus une fois, même s'il répond à plusieurs règles. Sa priorité est la première entrée correspondante. Le nom inconnu tente d'être analysé comme une chaîne de type ; illisible type/hue provoque une erreur de conversion.
- Une requête non vide efface les FindItem/FindCount/GetFoundItems précédents avant la sélection ; aucune correspondance ne laisse des résultats vides. Exception : un tableau vide ou une liste de chaînes vide renvoie "" AVANT la recherche et conserve les résultats précédents. Ne comptez pas FindCount comme un nouveau résultat après un tel appel.
- Changer les définitions de AddFindList/ClearFindList/DeleteFindList ne change pas l'ensemble déjà trouvé. L'autre recherche dans ce runtime remplace FindItem et le tableau global, alors enregistrez GetFoundItems avant la recherche imbriquée.
- Les définitions sont dans l'état d'exécution du script donné. Un autre environnement d'exécution indépendant possède son propre ensemble ; la fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre kit, appelez d'abord ClearFindList("name"). La modification des définitions n'efface pas les FindItem/FindCount/GetFoundItems qui ont déjà été reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare le texte stocké. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Sélectionnez une ressource par priorité et transférez une pile - script direct

**Paramètres et déroulement de l’exécution :**

- À false, l'or a la priorité sur le deuxième type, même à de plus grandes distances. Les rayons 2 et maxZ=5 limitent les candidats ; ils ne garantissent pas le droit de récupérer la chose.
- Il s'agit d'une véritable action de jeu : seul le premier objet trouvé est transféré. Le résultat MoveItem ne signifie pas que le serveur a confirmé l'intégralité du déplacement.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Enregistrez le mobile le plus proche de deux notoriétés - fonction script

**Paramètres et déroulement de l’exécution :**

- Sept paramètres : deux body, monde, rayon 12, codes 5 ou 6, le plus proche en premier, différence Z pas supérieure à 10, ignoré exclu. Il n’y a que sélection et sauvegarde ; le script attaquant doit vérifier séparément les conditions appropriées.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Compter les stocks de plusieurs types à partir d'un tableau - classe de script

**Paramètres et déroulement de l’exécution :**

- déclarer les types de variables[1] crée les indices 0 et 1 dans ce moteur. Les unités des deux types sont additionnées, pas le nombre de piles. backpack limité au contenu direct ; Les sacs insérés ne sont pas inclus ici.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
