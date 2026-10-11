[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Mesure la distance dans les cellules en fonction des différences X/Y maximales. Il s’agit d’une estimation géométrique sans recherche de chemin.

## Paramètres

- `id` — Un argument : serial ou l'alias de l'objet chargé, la distance à laquelle vous souhaitez accéder.
- `ObjID` — Un argument : serial ou l'alias de l'objet chargé, la distance à laquelle vous souhaitez accéder.
- `x` — Deux arguments : destination mondiale. Le début est GetX(self), GetY(self).
- `y` — Deux arguments : destination mondiale. Le début est GetX(self), GetY(self).
- `id1` - Sous forme de trois arguments - serial/alias de l'objet dont les coordonnées servent d'origine.
- `x1` — Sous forme de quatre arguments, les coordonnées de l'origine. Aucun objet n'est nécessaire pour ce formulaire.
- `y1` — Sous forme de quatre arguments, les coordonnées de l'origine. Aucun objet n'est nécessaire pour ce formulaire.
- `x2` — Dans les formulaires avec trois/quatre arguments, les coordonnées de fin. Ne les confondez pas avec serial du deuxième objet.
- `y2` — Dans les formulaires avec trois/quatre arguments, les coordonnées de fin. Ne les confondez pas avec serial du deuxième objet.

## Valeur de retour

int - max(abs(x2-x1), abs(y2-y1)) : horizontale, verticale et diagonale par rapport à une cellule adjacente ont une distance 1. La hauteur Z et les obstacles ne sont pas pris en compte. Pour l'inconnu serial, la forme à un argument renvoie 0 ; pour un objet existant en l'absence de caractère - 65535. Pour l'id1 inconnu, la forme à trois arguments utilise (0,0), alors vérifiez d'abord Exists(id1).

## Comportement

- La forme d'objet unique utilise le centre de portée World.RangeSize actuel et la dernière position dans la file d'attente des pas de la foule en mouvement. Lors du déplacement, le résultat peut différer du calcul via GetX/GetY.
- Les formulaires de coordonnées fonctionnent avec les numéros transmis. Pour les coordonnées du jeu, utilisez la plage 0..65535 ; les valeurs int extrêmes et le dépassement de différence ne sont pas des coordonnées prises en charge.
- L'équipe ne promet pas que l'objectif sera réalisable. Pour vous déplacer, vous avez besoin de MoveXY/NewMoveXY et de vérifier son résultat ; les murs peuvent allonger le chemin réel.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Vérifier la plage par rapport à la cible - script direct

**Paramètres et déroulement de l’exécution :**

- la cible est serial, pas type. La vérification Exists empêche que le zéro d'un objet inconnu soit confondu avec une cible proche.
- distance<=2 vérifie la plage X/Y. La visibilité et la praticabilité sont vérifiées séparément.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distance entre deux points - fonction script

**Paramètres et déroulement de l’exécution :**

- x1=100, y1=200, x2=103, y2=204. Les différences sont 3 et 4.
- Le résultat est 4, pas 7 et non pas l'euclidien 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3. Partez d'un objet et de votre personnage - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux arguments x/y utilisent la position actuelle self. Les trois arguments id1/x2/y2 vous permettent de spécifier explicitement l'objet de départ.
- A position constante, les deux quantités sont égales à 3. Les coordonnées doivent rester dans les limites de la carte.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
