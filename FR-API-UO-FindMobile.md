[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Recherche le personnage/créature chargé le plus proche à l'aide de filtres de chaîne communs. Le joueur lui-même est exclu.

## Paramètres

- `stateFilter` - Généralement tous / vivants / morts ; facultatif. Tous les arguments de l'implémentation sont des chaînes de filtre, il est donc acceptable de combiner plusieurs mots en un seul argument.
- `rangeFilter` - Généralement tout / proche (0..4) / moyen (5..9) / loin (de 10 au rayon total). Le rayon numérique n'est pas accepté à cette position ; la limite globale change via UO.FindDistance(value).
- `verticalFilter` - tout / dessus / dessous. ci-dessus : candidat.Z > self.Z, ci-dessous : candidat.Z < self.Z. Il ne s’agit pas d’un plancher ou d’une tolérance numérique Z.
- `directionOrKind` — La quatrième position du formulaire avec quatre arguments : tous, nord/sud/est/ouest ou humain/npc/mob. Peut être une chaîne composée.
- `directionFilter` — La quatrième position du formulaire avec cinq arguments : tout ou la comparaison X/Y nord/sud/est/ouest. Il s'agit de l'emplacement par rapport à self, pas de la direction de vue.
- `kindFilter` - Cinquième position : tous/humains/npc/mob. L'humain comprend les corps masculins et féminins : 0x0190 - humain masculin, 0x0191 - humaine féminine, ainsi que les corps standard d'elfe/gargouille et de fantôme. Liste complète : humain. npc - IsNpc et humain ; mob - IsNpc et PAS humain. Les mots monstre et femelle ne sont pas acceptés.

## Valeur de retour

int : serial d'un mobile, ou 0 s'il n'y a pas de correspondances. Ce n'est pas une quantité, ni un tableau, ni type ni bool. Check found != 0 signifie la présence du résultat ; comparaison trouvée == true n'est pas valide dans C# : int n'est pas comparable à bool.

## Comportement

- S'applique aux arguments UO.FindMobile : 0 à 5. Les arguments de queue manquants sont tous. Chaque argument peut contenir un ou plusieurs mots séparés par un espace, une tabulation, une virgule, un point-virgule, | ou +. Toutes les conditions sont combinées via AND ; symbole | ne signifie pas ici OR.
- La recherche porte uniquement sur les mobiles téléchargés, exclut self et limite la distance au maximum (1, UO.FindDistance()). La distance est mesurée selon la règle max(abs(dx), abs(dy)); un carré diagonal compte pour un. Pour les objets en mouvement, la distance peut prendre en compte la file d'attente des pas, et les comparaisons X/Y/Z lisent les coordonnées actuelles.
- Le plus proche est sélectionné parmi ceux qui conviennent ; à égale distance - plus petit serial. Renvoie int serial ou 0 plutôt que true/false, nombre ou tableau.
- UO.FindMobile ne modifie pas FindItem/FindCount/GetFoundItems, ne s'applique pas Ignore et UO.FindVertical et ne vérifie pas la visibilité, la praticabilité ou la ligne de vue. Il ne déplace pas, ne cible pas et ne charge pas les objets distants.
- Les rayons numériques/Z/directions, les mots monstre, nord-est, nord-ouest, sud-est, sud-ouest ne sont pas des filtres. Un mot inconnu provoque une erreur lors de la vérification d'un candidat ; s'il n'y a pas de candidats, cette section ne pourra pas être exécutée. Pour une zone diagonale, combinez nord-est, etc. ; pour la vérification numérique, utilisez les propriétés des objets trouvés ou UO.GetMobiles().

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Rechercher et vérifier le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- Passé tout, tout, ci-dessus : La hauteur de l'objet est strictement supérieure au Z du personnage. Z égal ne convient pas.
- 0 est traité avant la lecture des propriétés. Print affiche ID, le nom et les hauteurs ; aucune action de jeu n'est déclenchée.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Combinaison de conditions avec rayon temporel - fonction script

**Paramètres et déroulement de l’exécution :**

- 18 - limite externe ; vivants, proches, tous, tous, la foule fixe des conditions de coopération. près reste la plage jusqu'à 4, moyenne - 5..9, loin - de 10.
- Renvoie enfin le rayon précédent lors d'une achèvement normale ou d'une erreur gérée. Le script n'étend pas le chargement du monde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fonction complète pour le filtre composite - Classe de script

**Paramètres et déroulement de l’exécution :**

- La chaîne « nord-est » est transmise à l'assistant. Il s'agit de plusieurs conditions d'une même demande, et non d'une recherche séquentielle d'objectifs différents.
- FindAndDescribe est déclaré dans son intégralité. Il renvoie ID/0 sans changer la cible ou le personnage.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Trouvez la créature et vérifiez séparément la distance exacte - script direct

**Paramètres et déroulement de l’exécution :**

- Alive/all/all/all/mob - cinq positions prises en charge. La distance 2 est vérifiée une fois le résultat le plus proche obtenu.
- Un tel script ne vérifie pas le chemin vers la créature et ne commence pas à bouger.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
