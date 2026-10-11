[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

En un seul parcours, il recherche différents graphiques, couleurs et conteneurs et renvoie celui trouvé ID. La liste complète est lue via GetFoundItems.

## Paramètres

- `ObjTypes` - Élément graphique/body, pas serial. 0..65534 - graphiques spécifiques ; -1 ou 0xFFFF - n'importe lequel. Les autres int négatifs dans ce client suppriment également le filtre.
- `Colors` — La teinte, pas le nombre d'éléments. 0 - objet non peint ; -1 ou 0xFFFF - n'importe quel hue. Les autres négatifs int suppriment également le filtre de couleur.
- `Containers` - Masse : UO.Ground(), 0, -1, 0xFFFFFFFF ou chaîne ground. Sac à dos : ficelle backpack ou son serial. Le nombre décimal/hexadécimal serial et le nom AddObject sont acceptés. my sélectionne l'intégralité de l'inventaire de son personnage, y compris l'équipement et les sacs attachés. Un nom inconnu provoque une erreur de script. Vérifiez le serial résultant : le 0 explicite sélectionne le sol. Les noms ground/backpack sont plus clairs que les désignations numériques, qui diffèrent selon les familles de commandes.
- `InSub` - Obligatoire true/false (1/0). false - contenu direct d'un conteneur spécifique ; true – sacs imbriqués également chargés. Pour la terre, la récursivité ne change rien. my sélectionne déjà tout l'inventaire du personnage.

## Valeur de retour

int : serial première correspondance dans l'ordre de parcours local ; 0 s'il n'y a pas de correspondance. Pas graphic, count, array ou bool. Vérifiez le résultat != 0, pas le résultat == true ou le résultat == 1. Une pile est considérée comme un objet ; Mobile - un objet et une unité. L'ordre n'implique pas la proximité et n'est pas garanti entre les recherches.

## Comportement

- Le tableau est transmis ; une seule valeur est également traitée comme un tableau d'un élément. déclarer les valeurs des variables[1] crée les indices 0 et 1 : remplissez chacun. Les types et les couleurs sont des options indépendantes et non des paires par index. Un masque « n’importe » dans n’importe quelle position ou un tableau vide de types/couleurs supprime ce filtre. Un tableau vide de conteneurs sélectionne l'inventaire du personnage. Les répétitions et les intersections de conteneurs ne dupliquent pas ID.
- Les quatre arguments positionnels sont nécessaires. Il n'y a pas d'arguments facultatifs.
- Earth utilise les FindDistance et FindVertical de ce script, exclut self et inclut l'élément et le mobile appropriés. La recherche dans un conteneur spécifique n’applique pas ces limites de distance/hauteur. Dans les deux cas, les Ignore et les objets détruits sont exclus.
- Avant le contournement, FindItem, FindCount, FindFullQuantity et GetFoundItems sont effacés. Ils se rapportent alors à cette recherche ; une recherche vide laisse des zéros et un tableau vide. FindFullQuantity résume le maximum (1, Montant) des éléments et par 1 pour Mobile. FindQuantity lit la quantité actuelle FindItem. Enregistrez GetFoundItems si, après une autre recherche, la liste précédente est toujours nécessaire.
- Le pont traverse les éléments chargés une fois, puis le mobile si le terrain est sélectionné. Le type, la couleur et au moins un conteneur doivent correspondre. Un objet est compté une fois, même s'il remplit plusieurs conditions. Il n’y a pas de traversée complète et répétée du monde pour chaque combinaison.
- Seules les données reçues par le client sont lues. Les conteneurs ne s'ouvrent pas, les cellules de la carte ne se chargent pas, il n'y a pas de transfert. Un résultat vide ne prouve pas que le coffre sur le serveur est vide. Si un lien actif est nécessaire, cochez Connected : la recherche elle-même lit l'état local.
- La première correspondance locale est stockée ici ; un nom inconnu ne fait pas basculer la recherche vers le sac à dos. Ground accepte également 0 ; votre FindDistance par défaut 18, maximum 255. Ce sont les caractéristiques de ce client.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Deux graphiques au sol - script direct

**Paramètres et déroulement de l’exécution :**

- les types contiennent de l'or 0x0EED et de la perle noire 0x0F7A ; une couleur = -1 - n'importe quel hue, un Ground - terre. false ne change rien sur terre. Les limites de recherche actuelles s'appliquent. ID, le nombre d'objets et la somme des unités sont affichés.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. De l'or dans le sac à dos et au sol - fonction script

**Paramètres et déroulement de l’exécution :**

- types - uniquement de l'or; couleurs - n'importe quel hue. Conteneurs - backpack et terrains ; true comprend des sacs imbriqués. Les objets/piles et les unités des deux zones sont sortis, chaque objet étant compté une fois.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

### 3. Fonction complète avec liste de résultats - Classe de script

**Paramètres et déroulement de l’exécution :**

- SearchTypesIn(container,firstType,secondType) renvoie un Array<int>, alors que la commande intégrée renvoie un seul int ID. La fonction complète ci-dessus remplit les tableaux, recherche de manière récursive et copie immédiatement GetFoundItems. Main vérifie chaque ID stocké et le sort.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
