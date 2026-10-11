[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

Crée ou remplace une classe d'équipement personnalisée pour classMask dans UO.AttackNearest. Vous choisissez un nom et des choses graphic/type ; les titres de poste intégrés ne sont pas requis.

## Paramètres

- `name` — Une chaîne non vide avec votre nom, par exemple "DTMH", "my_group", "archer_with_shield". La casse n'a pas d'importance, les espaces autour des bords sont supprimés. | , ; interdit : ce sont des séparateurs prioritaires. any/all/-1 sont réservés à la désactivation du filtre.
- `required` — Un type, un tableau plat d'alternatives ou un tableau de groupes obligatoires. Chaque groupe est type ou un tableau plat. Vous avez besoin d'au moins une chose de chaque groupe ; Les groupes obligatoires vides ne sont pas autorisés. Chaque type est une chaîne int/numérique/hexadécimale 1..65534. L'imbrication plus profonde qu'un ensemble de groupes n'est pas acceptée. Ce sont des choses graphic, pas des caractères serial et non body.
- `forbidden` — type facultatif ou tableau plat de types illégaux. Par défaut, il n’y a aucun élément interdit ; un tableau vide est également autorisé. Si un tel article est porté, la règle ne correspond pas. Les mêmes limites 1..65534 ; -1/any ne sont pas acceptés ici. Il est impossible d’interdire complètement toutes les alternatives à un groupe obligatoire.

## Valeur de retour

int 1 - la règle a été vérifiée et enregistrée. Un type/nom non valide/un groupe requis vide/une incohérence provoque une erreur de script, qui peut être détectée par try/CATCH ; la règle précédente demeure. Ne renvoie pas serial ou les caractères trouvés, et ne démarre pas d'attaque.

## Comportement

- Le nom est une étiquette personnalisée, pas un métier de serveur. Vous pouvez appeler la règle DTMH, my_group ou tout autre mot. Le moteur ne détermine pas les compétences/classes sur le serveur par nom de personnage.
- En cas d'obligation, un type ou un tableau plat signifie au moins un élément de la liste. Un tableau de groupes signifie : vous avez besoin d’au moins un élément de CHAQUE groupe. Par exemple, [cuir, douelles] nécessite du cuir ET un bâton. Il s’agit d’un ensemble d’alternatives et non d’une obligation de porter toute la garde-robe répertoriée.
- Tout objet porté depuis l'interdit exclut le personnage de cette règle, même si les conditions requises sont remplies. Le cuir et une chaîne interdite ne satisfont pas à la règle du cuir. D'autres règles continuent d'être testées.
- Seuls les articles chargés portés sur les couches 1..24 à l'exception du sac à dos 21 sont comptés. Le contenu du sac à dos/coffre, de la monture 25, du magazine 26..28 et de la banque 29 ne sont pas considérés comme des vêtements. Compare graphic/type ; Les éléments serial, nom et hue ne sont pas utilisés ici.
- La liste ne correspond pas sans l’équipement approprié chargé. L'absence d'un élément interdit dans les données locales ne prouve pas son absence sur le serveur si le serveur n'a pas encore envoyé le matériel. Le client ne devine pas les données cachées.
- Les règles appartiennent à un script d'exécution, y compris ses fonctions et Comprend ; ne sont pas transférés vers d'autres lancements indépendants et ne sont pas enregistrés dans le profil. Au redémarrage, définissez-les à nouveau, par exemple par la procédure générale de configuration. Un SetClassMask répété remplace la règle du même nom, seulement après que les nouvelles données ont été entièrement vérifiées.
- Les tableaux sont copiés lors de l'enregistrement. Changer le tableau d'origine ne change pas la règle : répétez SetClassMask. Plusieurs règles de correspondance sont résolues par l'ordre des noms dans classMask. Il n’existe pas de tables standard pour les vêtements des serveurs.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. DTMH : votre propre skin sans chaîne - script direct

**Paramètres et déroulement de l’exécution :**

- DTMH - juste votre nom. Les valeurs dans myLeather/forbiddenChain sont des exemples : remplacez/complétez par le vrai graphic de votre serveur. Une liste plate signifie OR, pas un ensemble complet.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Vos noms, vos affaires et l'ordre d'attaque - une fonction du script

**Paramètres et déroulement de l’exécution :**

- DTMH est sélectionné en premier ; seulement s'il n'y a pas de DTMH approprié - lourd, alors chasseur. DTMH sur les cellules 10 a la priorité sur lourd sur les cellules 2. Pour inverser l'ordre, modifiez la ligne classMask. Parmi les deux DTMH, le plus proche est sélectionné.
- Gear est une fonction utilisateur complètement réduite C#, pas une commande distincte UO. Les deux tableaux dans Gear (cuir, portées) forment deux groupes obligatoires. L'ajout d'un type au cuir élargit les alternatives ; ne nécessite pas le port de deux articles en cuir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var notoriety = "5|6";
    var distance = 12;
    var body = -1;
    var maxZ = 8;
    dynamic nearest = true;
    var color = -1;
    var classMask = "DTMH|тяжёлый|охотник";
    dynamic aliveOnly = true;
    dynamic visibleOnly = true;
    var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
    if (Truth(enemy == 0))
    {
        UO.Print("No matching enemy; no attack sent");
        return null;
    }

    UO.AddObject("selected_enemy", enemy);
    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ensemble complet des types requis via déclaration de variable - classe de script

**Paramètres et déroulement de l’exécution :**

- déclarer la variable requise[1] crée deux éléments avec les index 0 et 1. Les deux groupes imbriqués nécessitent un torse ET une arme ; plat [torsoType,weaponType] signifierait torse OU arme.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Changez de vêtements en règle avant la prochaine attaque - script direct

**Paramètres et déroulement de l’exécution :**

- La réinscription remplace une copie du règlement. L'ancien nom reste le même, il n'est donc pas nécessaire de réécrire la ligne de priorité.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
