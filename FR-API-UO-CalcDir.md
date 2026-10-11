[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcule la direction d'un point du monde à un autre. Le personnage ne bouge pas.

## Paramètres

- `Xfrom` — Coordonnée X du point de départ.
- `Yfrom` — Coordonnée Y du point de départ.
- `Xto` — La coordonnée d'affectation X.
- `Yto` — La coordonnée d'affectation Y.

## Valeur de retour

int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.

## Comportement

- Calculez uniquement les coordonnées : pas de lots, pas d'attente, pas de chargement de carte, pas de vérification d'obstacles, pas de Z, pas de carte du monde. L'équipe ne recherche pas de parcours praticable et ne garantit pas la réalisation de l'objectif. Les points doivent appartenir au même système de coordonnées ; éviter les obstacles peut allonger le chemin.
- Les quatre paramètres sont nécessaires. Envoyez les coordonnées mondiales int dans la plage documentée 0..65535. object ? dans la signature indique un adaptateur universel, pas le ID de l'article. Ces commandes n'ont pas de valeurs par défaut, de coordonnées à l'intérieur du coffre, de cinquième Z et de surcharge avec un seul objet.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Calcul direct - script direct

**Paramètres et déroulement de l’exécution :**

- Origine (100,100), destination (101,100) : X augmente, Y ne change pas. Retours principaux int 2 - est. La commande move n'est pas appelée.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. Vérifier correctement le résultat est une fonction du script

**Paramètres et déroulement de l’exécution :**

- Les deux points sont égaux (100,100). direction=100 signifie une correspondance, donc Main renvoie string "déjà là". À différents moments, une autre branche fonctionnera. C'est 100 qui est coché, pas true.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Analyse complète du script - classe de script

**Paramètres et déroulement de l’exécution :**

- En passant de (20,20) à (19,21), X diminue, Y augmente : UO.CalcDir renvoie 5. RebuildDirection montre toutes les branches de cet algorithme et donne également 5. Principal renvoie "5:5". Les quatre paramètres assistants ont la même signification de coordonnées.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
