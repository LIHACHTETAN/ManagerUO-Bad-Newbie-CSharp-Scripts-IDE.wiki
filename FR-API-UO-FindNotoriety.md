[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Recherche un autre mobile un par un body/type et une notoriété autorisée. Convient lorsque vous avez besoin d’un certain type de personnage avec la bonne attitude ; les formes avancées vous permettent de contraindre le rayon, la hauteur et hue. Il ne s'agit que d'une sélection d'objet, pas d'une attaque.

## Paramètres

- `type` — Un corps numérique graphic ou une chaîne hexadécimale ; pas serial, pas type de l'article porté et non du tableau. 0x0190 (400) - humain de sexe masculin, 0x0191 (401) - humaine de sexe féminin ; Ce sont différents filtres de précision. Les deux body nécessitent des appels séparés ou GetMobiles avec masque. -1 ou 0xFFFF - n'importe quel corps.
- `notoriety` — Statut de la relation avec le personnage reçu du serveur : 0 — inconnu, 1 — Innocent, 2 — Allié, 3 — Gris, 4 — Criminel, 5 — Ennemi, 6 — Meurtrier, 7 - Invulnérable. Le nombre signifie un statut ; "5|6" ou un tableau de nombres - l'un des éléments ci-dessus. Ce n'est pas la couleur des vêtements ou de la classe. Un nombre négatif (généralement -1), 0xFFFF, "any", une chaîne vide ou un tableau vide désactive séparément ce filtre. Une chaîne invalide sans nombres valides ne trouve personne. L'ordre des statuts ne définit pas la priorité. Le filtre 5 sélectionne l'ennemi plutôt que de sélectionner automatiquement n'importe quel NPC/monstre ; les valeurs réelles dépendent du serveur. Plusieurs valeurs sont combinées sous forme de OR : le nombre 5, la chaîne "5|6", ou un tableau plat de nombres/chaînes numériques. Vous pouvez mélanger des tableaux plats et des arguments individuels. L'ordre des valeurs ne fixe pas de priorité. Les jetons non numériques sont exclus ; un masque complètement erroné ne trouve rien. Les tableaux imbriqués ne sont pas des nombres et sont ignorés en tant qu'éléments non valides ; les masques multidimensionnels ne sont pas pris en charge. Caractéristique de la forme numérique à deux arguments : seul un code négatif désactive le filtre, le numérique 0xFFFF est considéré comme un code littéral et ne trouve généralement personne.
- `distance` — Rayon horizontal en cellules incluses : 5 permet la distance 0..5. La distance est max(abs(dx),abs(dy)), donc la diagonale adjacente est également 1. Par défaut ou si le nombre est négatif, c'est UO.FindDistance() qui est utilisé plutôt qu'une recherche illimitée. 0 laisse la même cellule X/Y. Pas la longueur du parcours ; les obstacles et les sols ne sont pas vérifiés par ce paramètre.
- `nearest` - false/0 par défaut : première correspondance dans l'ordre d'énumération mondiale, aucune garantie de ID le plus proche ou le plus petit. true/1 : le plus proche, s'il est égal, plus petit serial.
- `maxZ` — Abs maximum (Z de la cible - Z du propre personnage), inclus, en unités Z du monde. Il ne s'agit pas du nombre d'étages ou de cellules X/Y. maxZ=4 avec le joueur Z 10 autorise la cible Z 6..14 ; 0 nécessite exactement la même hauteur. Par défaut/pour un nombre négatif, UO.FindVertical() est pris. Dans les escaliers, un Z égal peut éliminer la cible souhaitée. Même une petite différence de Z ne prouve pas l’accessibilité du sol.
- `color` — Teinte de mobile lui-même : int ou chaîne numérique/hexadécimale. Nombre négatif (-1 par défaut) et 0xFFFF - n'importe quel hue ; 0 est exactement hue 0, et non n'importe quelle valeur. Pas la couleur de la bande de notoriété ni la teinte des vêtements. Ce paramètre ne vérifie pas la couleur de l'article porté.
- `container` - Absent par défaut : monde. Lorsqu'ils sont spécifiés, ground/"ground"/UO.Ground(), les nombres 0/1 et -1/"my" sont acceptables comme désignations de monde compatibles dans cette commande particulière. Un conteneur serial explicite ou "backpack" renvoie 0 : il n'y a aucun mobile à l'intérieur du conteneur. N'ajoute pas de recherche d'objets.

## Valeur de retour

int - serial du mobile sélectionné ou 0 s'il n'y en a pas. Il s'agit de ID, et non de graphic/type, le nombre d'objets trouvés ou true/false : utilisez if (found != 0) { ... }, not found == true. Un ID trouvé peut être transmis à UO.AddObject, UO.Attack ou UO.Follow, mais chaque action de jeu est appelée séparément.

## Comportement

- La recherche ne lit que les mobiles déjà téléchargés par le client ; les enregistrements détruits et Ignore sont exclus. L'appel lui-même n'ouvre pas la cible, n'attaque pas, ne va pas vers la cible et ne demande pas d'objets distants au serveur.
- La distance est géométrique max(abs(dx),abs(dy)), et non la longueur de l'itinéraire. La proximité ne garantit pas l'absence de mur ni l'accessibilité d'un autre étage. La condition peut changer au retour.
- La vie, la furtivité et la ligne de vue ne sont pas automatiquement vérifiées. S'ils sont importants, utilisez GetMobiles avec aliveOnly/visibleOnly ou vos propres chèques. Avoir un serveur avec le statut Ennemi ne rend aucun NPC éligible.
- Des arguments 2 à 7. Pour transmettre maxZ, vous devez spécifier la distance précédente et la plus proche. Pour une notoriété multiple dans cette commande, utilisez un seul masque "5|6" ou un tableau plat dans le deuxième argument ; le troisième argument est la distance, pas le deuxième statut.
- Une différence de forme importante : deux arguments de notoriété NUMÉRIQUE appellent bridge.FindNotoriety, rejetant les anciens FindItem/FindCount/GetFoundItems et enregistrant toutes les correspondances. Deux arguments STRING/ARARY, ainsi que tous les formulaires avec des arguments 3..7, renvoient uniquement ID, en conservant les mêmes champs Find*. Ne lisez pas FindCount comme le résultat d'une requête étendue.
- Toutes les formes excluent self et Ignore, utilisez la limite Z ; filtres live/visibles et aucune ligne de vue. Aucune correspondance ne renvoie 0. L'illisible type/distance/maxZ/color provoque une erreur de conversion.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Comptez les hommes et les femmes ayant une réputation d'ennemi - script direct

**Paramètres et déroulement de l’exécution :**

- 0x0190 (400) est un corps humain masculin, 0x0191 (401) est un corps humain féminin. 5 - Ennemi. Chaque appel reçoit UN body ; la chaîne 0x0190|0x0191 n'est pas prise en charge à cette position. Les FindDistance/FindVertical actuels sont utilisés.
- Après le deuxième appel, FindItem/FindCount/GetFoundItems font référence aux corps féminins uniquement ; la première quantité est stockée dans menCount. L'homme/la femme renvoyé est le premier serial ou 0, pas le numéro. NPC avec de tels organismes peuvent également être inclus dans le résultat ; les fantômes et autres races ne sont pas inclus dans ces deux body.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

### 2. Le plus proche des deux statuts limités en hauteur - fonction de script

**Paramètres et déroulement de l’exécution :**

- -1 dans le premier paramètre — n'importe quel corps ; -1 dans le sixième - n'importe quel hue. ground - paix. FindCount n'a pas été mis à jour depuis ce formulaire ; utilisation trouvée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Tableau d'états dans le deuxième paramètre - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Le tableau contient deux codes. Les arguments de queue manquants signifient le rayon actuel/Z, le plus proche=false et tout hue. Ce n'est pas l'entrée UO.FindNotoriety(type,5,6) : là 6 serait le rayon.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
