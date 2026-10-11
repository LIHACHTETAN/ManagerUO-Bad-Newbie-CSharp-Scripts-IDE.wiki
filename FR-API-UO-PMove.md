[Українська](API-UO-PMove) · [Русский](RU-API-UO-PMove) · [English](EN-API-UO-PMove) · [Deutsch](DE-API-UO-PMove) · [Français](FR-API-UO-PMove) · [Italiano](IT-API-UO-PMove) · [Español](ES-API-UO-PMove) · [繁體中文](ZH-TW-API-UO-PMove) · [日本語](JA-API-UO-PMove) · [한국어](KO-API-UO-PMove)

# UO.PMove

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de 30 secondes.

## Paramètres

- `targetX` — Ciblez le monde X.
- `x` — Ciblez le monde X.
- `targetY` — Ciblez le monde Y.
- `y` — Ciblez le monde Y.
- `z` — Le troisième argument compatible est accepté mais ignoré. Pour contrôler la hauteur, utilisez MoveXYZ.

## Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

## Comportement

- Il s'agit d'un simple mouvement vers la cible avec une pause 75 ms entre les tentatives, sans recherche complète de détour. Pour les nouveaux scénarios avec obstacles, utilisez NewMoveXY.
- Si les valeurs exactes X/Y ne sont pas atteintes dans les 30 secondes, un message s'affiche. Vous ne pouvez pas obtenir de succès à partir du résultat void ; comparer les coordonnées.
- MoveOff désactive les étapes clés de cette commande, MoveOn la réactive. PMove avec le mouvement désactivé peut toujours attendre jusqu'à la limite.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Passez la cellule suivante - script direct

**Paramètres et déroulement de l’exécution :**

- x/y spécifie la destination. MoveOn active les étapes clés.
- PMove ne renvoie pas de nombre : la position est lue séparément.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

### 2. Vérifier le résultat par coordonnées - fonction de script

**Paramètres et déroulement de l’exécution :**

- Remplacez 1445/1690 par votre point accessible.
- Le contrôle compare les deux coordonnées ; L'unité ne convient pas si UO.PMove(...).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Le formulaire compatible avec le troisième argument est la classe de script

**Paramètres et déroulement de l’exécution :**

- X/Y correspond à ceux actuels, il n'est donc pas nécessaire d'y aller.
- z=20 est ignoré et ne monte pas au dernier étage. Pour cela, vous avez besoin de MoveXYZ avec un véritable point d'escalier.

## Vitesse de conduite standard

Intervalle minimum de pas : marche - marche 400 ms, course 200 ms ; équitation - marche 200 ms, course 100 ms.

Il s'agit de limites client standard et non de paramètres automatiquement définis pour votre partition. La vitesse du serveur et les modes de vol sont comptés séparément. Les minuteries de script peuvent ralentir le mouvement, mais ne réduisent pas ces limites.

Les étapes, les itinéraires, Follow, les commandes souris/touches et la carte utilisent la file d'attente partagée du personnage. Le remplacement de l'itinéraire, le virage ou l'ajustement de la position par le serveur n'annule pas la pause restante après la demande d'étape. Après le délai, il n'y a pas de rafale rapide pour compenser les images perdues. L’attente de confirmation, les obstacles et une mauvaise communication peuvent ralentir le mouvement.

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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```
