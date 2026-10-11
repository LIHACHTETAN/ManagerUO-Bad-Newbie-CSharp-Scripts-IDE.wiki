[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Mouvement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Mouvement des personnages, construction de chemins, portes, obstacles et retards de pas. Les commandes pour déplacer des objets se trouvent dans Articles → Moving Articles.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Follow | [UO.Follow](FR-UO-Topic-movement#uo-follow) - suivi d'arrière-plan, distance et arrêt. |
| Move | [UO.Move](FR-UO-Topic-movement#uo-move) |
| MoveXY | [UO.MoveXY](FR-UO-Topic-movement#uo-movexy) |
| MoveXYZ | [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz) |
| NewMoveXY | [UO.NewMoveXY](FR-UO-Topic-movement#uo-newmovexy) |
| Step | [UO.Step](FR-UO-Topic-movement-Part-2#uo-step) |
| StepQ | [UO.StepQ](FR-UO-Topic-movement-Part-2#uo-stepq) |
| PMove | [UO.PMove](FR-UO-Topic-movement#uo-pmove) |
| Direction | [UO.Direction](FR-UO-Topic-movement#uo-direction) |
| CalcDir | [UO.CalcDir](FR-UO-Topic-movement#uo-calcdir) |
| AlwaysRun | [UO.AlwaysRun](FR-UO-Topic-movement#uo-alwaysrun) |
| Exploration | [UO.GetPathArray](FR-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](FR-UO-Topic-movement#uo-getpatharray3d) · [UO.NewMoveXY](FR-UO-Topic-movement#uo-newmovexy) |
| GetPathArray | [UO.GetPathArray](FR-UO-Topic-movement#uo-getpatharray) |
| GetPathArray3D | [UO.GetPathArray3D](FR-UO-Topic-movement#uo-getpatharray3d) |
| ClientPath | [UO.ClientPath](FR-UO-Topic-profiles-configuration#uo-clientpath) - chemin d'accès au dossier client, pas à l'itinéraire du jeu ; voir Profils et configuration. |
| Doors | [UO.OpenDoor](FR-UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](FR-UO-Topic-movement#uo-laststepquseddoor) · [UO.moveOpenDoor](FR-UO-Topic-movement-Part-2#uo-moveopendoor) |
| Obstacles | [UO.IsWorldCellPassable](FR-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.SetBadLocation](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.moveThroughNPC](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveThroughCorner](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) |
| Paramètres de mouvement | [UO.moveCheckStamina](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveTurnCost](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [UO.moveBetweenTwoCorners](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) |
| Predicted X / Y / Z | [UO.PredictedX](FR-UO-Topic-movement#uo-predictedx) · [UO.PredictedY](FR-UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](FR-UO-Topic-movement#uo-predictedz) |
| Minuteries de mouvement | [UO.GetRunMountTimer](FR-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](FR-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](FR-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Mouvement

[UO.Move](FR-UO-Topic-movement#uo-move) · [UO.MoveXY](FR-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](FR-UO-Topic-movement#uo-movexyz) · [UO.NewMoveXY](FR-UO-Topic-movement#uo-newmovexy) · [UO.Step](FR-UO-Topic-movement-Part-2#uo-step) · [UO.StepQ](FR-UO-Topic-movement-Part-2#uo-stepq) · [UO.PMove](FR-UO-Topic-movement#uo-pmove) · [UO.MoveOn](FR-UO-Topic-movement#uo-moveon) · [UO.MoveOff](FR-UO-Topic-movement#uo-moveoff) · [UO.MoverStop](FR-UO-Topic-movement#uo-moverstop) · [UO.CancelMove](FR-UO-Topic-movement#uo-cancelmove) · [UO.Moving](FR-UO-Topic-movement#uo-moving) · [UO.IsMoving](FR-UO-Topic-movement#uo-ismoving) · [UO.GetRun](FR-UO-Topic-movement#uo-getrun) · [UO.IsRunning](FR-UO-Topic-movement#uo-isrunning) · [UO.AlwaysRun](FR-UO-Topic-movement#uo-alwaysrun) · [UO.FixWalk](FR-UO-Topic-movement#uo-fixwalk)

### Direction

[UO.Dir](FR-UO-Topic-movement#uo-dir) · [UO.Direction](FR-UO-Topic-movement#uo-direction) · [UO.GetDir](FR-UO-Topic-movement#uo-getdir) · [UO.GetDirection](FR-UO-Topic-movement#uo-getdirection) · [UO.CalcDir](FR-UO-Topic-movement#uo-calcdir) · [UO.PredictedDirection](FR-UO-Topic-movement#uo-predicteddirection)

### Orientation

[UO.GetPathArray](FR-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](FR-UO-Topic-movement#uo-getpatharray3d) · [UO.AddStep](FR-UO-Topic-movement#uo-addstep) · [UO.AddDir](FR-UO-Topic-movement#uo-adddir)

### Portes

[UO.OpenDoor](FR-UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](FR-UO-Topic-movement#uo-laststepquseddoor)

### Paramètres de mouvement

[UO.moveBetweenTwoCorners](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [UO.moveCheckStamina](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveOpenDoor](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [UO.moveThroughCorner](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [UO.moveThroughNPC](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveTurnCost](FR-UO-Topic-movement-Part-2#uo-moveturncost)

### Prédit X / Y / Z

[UO.PredictedX](FR-UO-Topic-movement#uo-predictedx) · [UO.PredictedY](FR-UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](FR-UO-Topic-movement#uo-predictedz)

### Minuteries de mouvement

[UO.GetRunMountTimer](FR-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](FR-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](FR-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.NewMoveXY

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-movement#uo-newmovexy)

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetPathArray3D

[Paramètres, résultat et tous les scénarios](FR-UO-Topic-movement#uo-getpatharray3d)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Parties de la référence

[1](FR-UO-Topic-movement) · [2](FR-UO-Topic-movement-Part-2)

## Référence complète des commandes

---

<a name="uo-adddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="uo-adddir-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddDir(object? arg0);
```

<a name="uo-adddir-paramètres"></a>
### Paramètres

- `directions` est une chaîne enregistrée dans la liste héritée. La signification et le format de la valeur dépendent du script compatible qui l'utilise.

<a name="uo-adddir-valeur-de-retour"></a>
### Valeur de retour

`void`. L'entrée ajoutée ne constitue pas une confirmation du mouvement.

<a name="uo-adddir-comportement"></a>
### Comportement

- La valeur est ajoutée à la liste `AddDir` de l'état d'exécution actuel. L'appel lui-même ne transmet pas de paquet de mouvement, ne déplace pas le personnage et ne dispose pas d'un getter public documenté pour lire cette liste.

<a name="uo-adddir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-adddir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="uo-adddir-1-enregistrez-la-direction-en-tant-quentrée-compatible-avec-lhéritage-sans-déplacer-le-personnage---scénario-direct"></a>
#### 1. Enregistrez la direction en tant qu'entrée compatible avec l'héritage sans déplacer le personnage. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Enregistrez la direction en tant qu'entrée compatible avec l'héritage sans déplacer le personnage.

```csharp
UO.AddDir("E");
```

<a name="uo-adddir-2-transmettez-la-valeur-de-la-variable-à-lancienne-liste-adddir---fonction-de-script"></a>
#### 2. Transmettez la valeur de la variable à l'ancienne liste AddDir. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Transmettez la valeur de la variable à l'ancienne liste AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="uo-adddir-3-chaque-appel-ajoute-une-autre-entrée-de-chaîne-à-létat-dexécution---cours-de-script"></a>
#### 3. Chaque appel ajoute une autre entrée de chaîne à l'état d'exécution. - cours de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une autre entrée de chaîne à l'état d'exécution.
- La procédure auxiliaire n'envoie pas non plus de commande de mouvement.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

---

<a name="uo-addstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="uo-addstep-signatures-c"></a>
### Signatures C#

```csharp
void UO.AddStep(object? arg0);
```

<a name="uo-addstep-paramètres"></a>
### Paramètres

- `directions` est la valeur que le runtime convertit en texte et ajoute à la liste de compatibilité `AddStep`. La direction elle-même n’est pas interprétable.

<a name="uo-addstep-valeur-de-retour"></a>
### Valeur de retour

`void`. L'appel ne renvoie pas de valeur et ne confirme pas le déplacement.

<a name="uo-addstep-comportement"></a>
### Comportement

- Chaque appel ajoute une représentation sous forme de chaîne de l'argument à la liste `AddStep` de l'état d'exécution actuel. Cette entrée héritée n'envoie pas de commande de mouvement et n'a pas de getter public dans l'implémentation actuelle.

<a name="uo-addstep-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-addstep-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="uo-addstep-1-écrivez-la-valeur-dans-la-liste-héritée--le-personnage-ne-bouge-pas---scénario-direct"></a>
#### 1. Écrivez la valeur dans la liste héritée ; le personnage ne bouge pas. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Écrivez la valeur dans la liste héritée ; le personnage ne bouge pas.

```csharp
UO.AddStep(2);
```

<a name="uo-addstep-2-valeur-du-texte-de-transmission--elle-est-stockée-sous-forme-denregistrement-plutôt-que-exécutée-sous-forme-de-direction---fonction-de-script"></a>
#### 2. Valeur du texte de transmission : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Passer la valeur du texte : elle est stockée sous forme d'enregistrement plutôt que exécutée sous forme de direction.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="uo-addstep-3-chaque-appel-ajoute-une-entrée-distincte-à-addstep-du-runtime-actuel---cours-de-script"></a>
#### 3. Chaque appel ajoute une entrée distincte à AddStep du runtime actuel. - cours de script

**Paramètres et déroulement de l’exécution :**

- Chaque appel ajoute une entrée distincte à AddStep du runtime actuel.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

---

<a name="uo-alwaysrun"></a>
## UO.AlwaysRun

[Українська](UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="uo-alwaysrun-signatures-c"></a>
### Signatures C#

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Lit ou modifie le paramètre de fonctionnement constant du profil ClassicUO actuel.

<a name="uo-alwaysrun-paramètres"></a>
### Paramètres

- `enabled` - `0` désactive le fonctionnement constant ; toute valeur non nulle l'active.

<a name="uo-alwaysrun-valeur-de-retour"></a>
### Valeur de retour

Le formulaire sans argument renvoie `1` si le paramètre est activé, `0` sinon. La forme d'argument renvoie `null`.

<a name="uo-alwaysrun-comportement"></a>
### Comportement

- La valeur est lue à partir du profil actuel. Le paramètre change `AlwaysRun` et enregistre le profil actuel. Sans profil actif, le getter renvoie `0` et le setter signale une erreur dans le journal client et ne modifie pas le paramètre.

<a name="uo-alwaysrun-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-alwaysrun-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.AlwaysRun();
UO.Print("AlwaysRun: " + Convert.ToString(result));
```

<a name="uo-alwaysrun-1-lisez-le-paramètre--1-signifie-que-le-fonctionnement-constant-est-activé---scénario-direct"></a>
#### 1. Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé. - scénario direct

**Paramètres et déroulement de l’exécution :**

- Lisez le paramètre ; 1 signifie que le fonctionnement constant est activé.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

<a name="uo-alwaysrun-2-activez-lexécution-constante-et-enregistrez-les-paramètres-de-profil-actuels---fonction-de-script"></a>
#### 2. Activez l'exécution constante et enregistrez les paramètres de profil actuels. - fonction de script

**Paramètres et déroulement de l’exécution :**

- Activez l'exécution constante et enregistrez les paramètres de profil actuels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

<a name="uo-alwaysrun-3-désactivez-lexécution-constante-uniquement-si-elle-est-actuellement-activée---cours-de-script"></a>
#### 3. Désactivez l'exécution constante uniquement si elle est actuellement activée. - cours de script

**Paramètres et déroulement de l’exécution :**

- Désactivez l'exécution constante uniquement si elle est actuellement activée.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-calcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="uo-calcdir-signatures-c"></a>
### Signatures C#

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcule la direction d'un point du monde à un autre. Le personnage ne bouge pas.

<a name="uo-calcdir-paramètres"></a>
### Paramètres

- `Xfrom` — Coordonnée X du point de départ.
- `Yfrom` — Coordonnée Y du point de départ.
- `Xto` — La coordonnée d'affectation X.
- `Yto` — La coordonnée d'affectation Y.

<a name="uo-calcdir-valeur-de-retour"></a>
### Valeur de retour

int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.

<a name="uo-calcdir-comportement"></a>
### Comportement

- Calculez uniquement les coordonnées : pas de lots, pas d'attente, pas de chargement de carte, pas de vérification d'obstacles, pas de Z, pas de carte du monde. L'équipe ne recherche pas de parcours praticable et ne garantit pas la réalisation de l'objectif. Les points doivent appartenir au même système de coordonnées ; éviter les obstacles peut allonger le chemin.
- Les quatre paramètres sont nécessaires. Envoyez les coordonnées mondiales int dans la plage documentée 0..65535. object ? dans la signature indique un adaptateur universel, pas le ID de l'article. Ces commandes n'ont pas de valeurs par défaut, de coordonnées à l'intérieur du coffre, de cinquième Z et de surcharge avec un seul objet.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

<a name="uo-calcdir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-calcdir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="uo-calcdir-1-calcul-direct---script-direct"></a>
#### 1. Calcul direct - script direct

**Paramètres et déroulement de l’exécution :**

- Origine (100,100), destination (101,100) : X augmente, Y ne change pas. Retours principaux int 2 - est. La commande move n'est pas appelée.
- int — code de direction : 0=nord, 1=nord-est, 2=est, 3=sud-est, 4=sud, 5=sud-ouest, 6=ouest, 7=nord-ouest. Les points correspondants donnent 100. Ce n'est pas bool : 0 signifie nord, pas échec ; 1 signifie nord-est, pas succès. Ne transmettez pas 100 à la commande step comme direction.
- Les coordonnées d'origine sont soustraites des coordonnées de destination, puis les signes des différences sont vérifiés. La diminution de Y est le nord, l'augmentation de X est l'est. Si les deux coordonnées changent, la diagonale est choisie quelle que soit l'ampleur des différences. Si les deux différences sont nulles - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="uo-calcdir-2-vérifier-correctement-le-résultat-est-une-fonction-du-script"></a>
#### 2. Vérifier correctement le résultat est une fonction du script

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

<a name="uo-calcdir-3-analyse-complète-du-script---classe-de-script"></a>
#### 3. Analyse complète du script - classe de script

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

---

<a name="uo-cancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="uo-cancelmove-signatures-c"></a>
### Signatures C#

```csharp
void UO.CancelMove();
```

Désactive l'autorisation de mouvements supplémentaires par le script via MoveOff.

<a name="uo-cancelmove-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-cancelmove-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-cancelmove-comportement"></a>
### Comportement

- Appelle MoveOff, qui met le runtime/manager dans l'état MoveEnabled=false. Pour réactiver le mouvement, MoveOn est nécessaire. La commande n'annule pas les étapes déjà envoyées.

<a name="uo-cancelmove-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-cancelmove-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="uo-cancelmove-1-refuser-le-mouvement---script-direct"></a>
#### 1. Refuser le mouvement - script direct

**Paramètres et déroulement de l’exécution :**

- Les commandes de mouvement suivantes respectent la résolution désactivée.

```csharp
UO.CancelMove();
```

<a name="uo-cancelmove-2-autoriser-à-nouveau-le-mouvement---fonction-de-script"></a>
#### 2. Autoriser à nouveau le mouvement - fonction de script

**Paramètres et déroulement de l’exécution :**

- MoveOn restaure explicitement la résolution.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="uo-cancelmove-3-arrêt-de-protection-en-cas-dabsence-de-connexion---classe-de-script"></a>
#### 3. Arrêt de protection en cas d'absence de connexion - Classe de script

**Paramètres et déroulement de l’exécution :**

- Une connexion déconnectée est utilisée comme condition pour interdire les étapes ultérieures.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="uo-dir-signatures-c"></a>
### Signatures C#

```csharp
int UO.Dir();
```

Lit la direction du caractère à partir du modèle client.

<a name="uo-dir-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-dir-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="uo-dir-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-dir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-dir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="uo-dir-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="uo-dir-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dir-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Changement par rapport : direction du personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-direction"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="uo-direction-signatures-c"></a>
### Signatures C#

```csharp
int UO.Direction();
```

Lit la direction du caractère à partir du modèle client.

<a name="uo-direction-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-direction-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="uo-direction-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-direction-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-direction-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="uo-direction-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="uo-direction-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-direction-3-regardez-le-changement-en-une-seconde---cours-de-script"></a>
#### 3. Regardez le changement en une seconde - cours de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans argument lisent leur valeur actuelle. UO.Wait(1000) donne une pause en millisecondes entre les prises de vue.
- Changement par rapport : direction du personnage. Un exemple ne change rien au monde et n’attend pas indéfiniment. Les événements au cours de cette seconde peuvent être manqués.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-fixwalk"></a>
## UO.FixWalk

[Українська](UO-Topic-movement#uo-fixwalk) · [Русский](RU-UO-Topic-movement#uo-fixwalk) · [English](EN-UO-Topic-movement#uo-fixwalk) · [Deutsch](DE-UO-Topic-movement#uo-fixwalk) · [Français](FR-UO-Topic-movement#uo-fixwalk) · [Italiano](IT-UO-Topic-movement#uo-fixwalk) · [Español](ES-UO-Topic-movement#uo-fixwalk) · [繁體中文](ZH-TW-UO-Topic-movement#uo-fixwalk) · [日本語](JA-UO-Topic-movement#uo-fixwalk) · [한국어](KO-UO-Topic-movement#uo-fixwalk)

<a name="uo-fixwalk-signatures-c"></a>
### Signatures C#

```csharp
void UO.FixWalk();
```

Imprime un avis indiquant que le correctif client natif existant FixWalk n'est pas requis par ClassicUO.

<a name="uo-fixwalk-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-fixwalk-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour.

<a name="uo-fixwalk-comportement"></a>
### Comportement

- La branche ExecuteLegacyManualAlias appelle uniquement SystemMessage. Il ne corrige pas le mouvement, la parole, les conteneurs ou le protocole réseau.

<a name="uo-fixwalk-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-fixwalk-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.FixWalk");
UO.FixWalk();
```

<a name="uo-fixwalk-1-avis-de-compatibilité---script-direct"></a>
#### 1. Avis de compatibilité - Script direct

**Paramètres et déroulement de l’exécution :**

- Le message décrit le manque de besoin de l'ancien correctif.

```csharp
UO.FixWalk();
```

<a name="uo-fixwalk-2-procédure-dappel---fonction-script"></a>
#### 2. Procédure d'appel - fonction script

**Paramètres et déroulement de l’exécution :**

- La procédure de compatibilité ne change pas le monde du jeu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

<a name="uo-fixwalk-3-suite-du-script---classe-de-script"></a>
#### 3. Suite du script - Classe de script

**Paramètres et déroulement de l’exécution :**

- Après le message de diagnostic, l'exécution continue.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```

---

<a name="uo-follow"></a>
## UO.Follow

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-signatures-c"></a>
### Signatures C#

```csharp
int UO.Follow();
int UO.Follow(object? arg0);
int UO.Follow(object? arg0, object? arg1);
int UO.Follow(object? arg0, object? arg1, object? arg2);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Permet le suivi en arrière-plan du caractère chargé/NPC ou du mouvement vers le point X, Y, Z. Pendant le mouvement, le client vérifie les conditions d'arrêt transmises ; le script continue son exécution immédiatement après l'appel.

<a name="uo-follow-paramètres"></a>
### Paramètres

- `target` — Caractère série/NPC : int, chaîne hexadécimale/décimale, lasttarget ou nom préalablement enregistré via AddObject. Ce ne sont pas des graphic/type ou des coordonnées. Vous ne pouvez pas vous suivre ni suivre un objet. 0 cesse de suivre. Sans arguments, Follow() l'arrête également ; la vue n'apparaît pas.
- `distance` — Tolérance X/Y dans les cellules : maximum |dx| et |dy|. Pour le caractère int 1..18, par défaut 1 ; La différence Z jusqu'à 16 est acceptable. Pour le point int 0..18, l'argument est requis : 0 nécessite un X/Y exact, 2 permet de s'arrêter dans deux cellules ; Z doit correspondre exactement. Une valeur non valide ne remplace pas le comportement précédent.
- `running` - Valeur compatible bool : true/1 - course, false/0 - marche ; la valeur par défaut est true. Les limites de vitesse, d'endurance, de paralysie et d'obstacles du serveur demeurent. L'indicateur n'accélère pas les étapes du serveur.
- `stopConditions` — Tableau facultatif de conditions d'arrêt : quatrième argument pour le caractère, sixième pour les coordonnées. Chaque élément est un tableau d'exactement trois valeurs [champ, comparaison, seuil]. le champ et la comparaison sont des chaînes, le seuil est int/double ; pour les drapeaux true/false (1/0) conviennent. Le déclenchement de TOUTE condition met fin à Follow (OR). Un tableau vide n'ajoute pas de conditions. Le nombre d'éléments n'est pas limité aux éléments fixes 3/5/10, mais est limité par la mémoire ; Les grandes listes sont vérifiées par morceaux. Les champs et unités autorisés sont répertoriés ci-dessous ; un champ inconnu, un opérateur ou une forme de tableau invalide provoque une erreur avant que l'ancien Follow ne soit remplacé.
- `x` - Uniquement les formulaires avec des arguments 5/6 : coordonnées du monde entier sur la carte actuelle, 0..65535 et à l'intérieur des limites de la carte chargée. Ce ne sont pas des coordonnées de fenêtre/gump ou serial. Il n'y a pas de transfert vers une autre carte.
- `y` - Uniquement les formulaires avec des arguments 5/6 : coordonnées du monde entier sur la carte actuelle, 0..65535 et à l'intérieur des limites de la carte chargée. Ce ne sont pas des coordonnées de fenêtre/gump ou serial. Il n'y a pas de transfert vers une autre carte.
- `z` — Uniquement les formulaires avec des arguments 5/6 : hauteur du monde entier -128..127. Cette hauteur est nécessaire à la réalisation, précisez donc le Z de la surface disponible du sol souhaité. Il n'y a pas de valeurs « Z » distinctes ni de sélection automatique de la hauteur.

<a name="uo-follow-valeur-de-retour"></a>
### Valeur de retour

int 1 (true) — le mode suivant a été accepté par le client, ou une demande d'arrêt a été effectuée ; int 0 (false) - aucun personnage approprié n'est chargé, le joueur est indisponible/mort, la cible est hors de vue, la distance est incorrecte ou le client ne soutient pas l'équipe. Ce n'est pas le résultat de l'arrivée, ni serial, ni le nombre de pas. Dans C# utilisez if (result != 0) ou if (result == 1); le résultat est de type int, pas bool. Des erreurs de type/nom d'objet inconnu peuvent provoquer une erreur de script. Pour les coordonnées, 0 signifie également X/Y/Z invalide ou tolérance. 1 signifie accepter uniquement la tâche en arrière-plan ; l'arrivée et l'occupation future doivent encore être confirmées.

<a name="uo-follow-comportement"></a>
### Comportement

- Exactement un mode Follow par client : personnage ou coordonnées. Un appel réussi remplace à nouveau la cible et les paramètres. Un défi raté n'annule pas l'objectif précédent. Pour suivre un personnage, il doit déjà être dans la liste des Mobiles chargés dans ClientViewRange ; le point de coordonnées peut être plus éloigné que la vue.
- Lorsque vous atteignez une distance proche du personnage, la marche s'arrête, mais le mode reste activé et reprend le mouvement lorsque la cible s'éloigne. Près du point de repère, la tâche se termine si la tolérance X/Y et le Z exact sont respectés. La commande ne signale pas une accessibilité garantie de l'itinéraire lors de son lancement.
- Follow(), Follow(0), MoverStop(), un mouvement manuel de la souris/flèche, une nouvelle route de script ou le suivi d'un client standard arrêtera ce mode. TerminateAll/Terminate("all") l'arrête également. L'annulation d'un script propriétaire toujours en cours d'exécution l'arrête Follow.
- Les deux modes se terminent lorsque la carte ou le personnage change, que le joueur meurt ou que la connexion est déconnectée. Le suivi du personnage s'arrête également lorsque la cible disparaît de la mémoire/de la vue. L'apparition ultérieure d'une cible ne déclenche pas automatiquement le mode : un nouveau Follow est nécessaire.
- La fermeture de IDE n'arrête pas le mode. La fin normale du script en cours d'exécution laisse Follow activé. Une pause de script n'est pas en soi une pause pour ce mode client ; avant de faire une pause, utilisez Follow(0) lorsque le mouvement doit s'arrêter.
- Pathfinder calcule le chemin en morceaux sur le flux de jeu ; une recherche incomplète n'est pas relancée. Pour mobile la mise à jour de l'itinéraire normal est limitée à 500 ms. Après un échec ou la fin d'un itinéraire sans approche, les trois premiers délais de nouvelle tentative sont de 1000 ms, puis de 2000, 4000 et d'un maximum de 5000 ms. Le compteur de rebonds est réinitialisé lorsque le joueur ou la cible X/Y/Z change ; changer la cible peut réduire l'attente jusqu'à 500 ms. Il n'y a pas de limite générale sur le nombre de répétitions pour une cible mobile disponible : le mode peut rester actif sans bouger, alors réglez-le sur écoulé ou arrêtez-le explicitement. La tâche de coordonnées se termine lorsque le chemin échoue complètement.
- Champs distance/temps : distance — distance actuelle jusqu'à la cible en cellules max(abs(dx),abs(dy)) ; hauteur — différence absolue Z en unités mondiales ; écoulé - millisecondes depuis que ce Follow a été accepté. distance > 12 s'arrête lorsque vous vous déplacez plus loin que 12 cellules, écoulé >= 30000 - après 30 secondes. Un Follow répété et réussi relance le compte à rebours.
- L'état de votre personnage : self.hp / self.mana / self.stam - valeurs actuelles ; self.hppercent / self.manapercent / self.stampercent - pourcentages 0..100 du maximum correspondant. Un maximum inconnu (<=0) signifie une valeur inconnue : la condition pour cette caractéristique n'est pas déclenchée, plutôt que de recevoir le 0 fictif.
- Champs logiques pour votre personnage : self.poisoned (empoisonné), self.paralyzed (paralysé), self.hidden (caché). Valeurs 1/0. Dans le tableau de conditions Follow, la règle pour le champ "self.paralysé" avec l'opérateur "=" et la valeur true cesse de suivre en cas de paralysie. Il s'agit du nom de chaîne du champ de règle, pas de la variable C# self.
- Champs cibles : target.dead - mobile mort, target.hidden - caché, target.visible - visible pour le client (pas CheckLOS), target.hp / target.hppercent - chargé HP/percent. Si HP max est inconnu, la condition HP échoue. Le serveur peut envoyer l'échelle relative HP du personnage de quelqu'un d'autre, donc hppercent est plus pratique pour cela.
- Champs cibles supplémentaires : target.notoriety - statut 0..7 (0 inconnu, 1 Innocent, 2 Allié, 3 Gris, 4 Criminel, 5 Ennemi, 6 Meurtrier, 7 Invulnérable) ; target.body — numérique graphic du corps. Ce ne sont pas des vêtements type. Par exemple target.notoriety != 2 arrête le suivi lorsque le statut d'allié est perdu.
- Une copie des conditions est capturée lors de l'appel, y compris les seuils numériques. La modification du tableau/variable source ne met pas à jour le mode ; répétez Follow avec le nouveau tableau. Le mode annulé ne reprend pas lui-même lorsque la condition n'est plus remplie.
- Les conditions sont vérifiées à la fois pendant le mouvement et lorsque le personnage se trouve déjà près de la cible. Une liste régulière comprenant jusqu'à 64 éléments est vérifiée dans une image de jeu, la vérification suivante n'a pas lieu avant 250 ms. Une liste plus grande - 64 éléments par image, puis une pause 250 ms. Le champ écoulé peut s'arrêter après le seuil pendant la durée du contrôle/trame : ce n'est pas un temporisateur précis.
- Tant que la première vérification de la liste entière n'est pas terminée, un nouvel itinéraire ne commence pas. Si la condition est déjà remplie, Follow renverra 1 pour la demande acceptée, puis s'arrêtera à la mise à jour sans la première étape. Des paquets de pas du mouvement précédent peuvent avoir déjà été envoyés.
- Les nouvelles conditions ne désactivent pas les raisons d'arrêt obligatoires : perte de cible/joueur/carte/lien, décès du joueur, annulation du propriétaire, Terminate tout et mouvement manuel/autre. Le code du script n'est pas exécuté sur le fil de jeu ; Seules les valeurs locales répertoriées sont vérifiées.
- Formes de coordonnées : Follow(x,y,z,distance,course) et Follow(x,y,z,distance,course,stopConditions). Les cinq premiers arguments sont requis. Follow(x,y,z) n'est pas une notation abrégée pour les coordonnées : les trois arguments signifient toujours cible, distance, course.
- En mode coordonnées, la distance dans la condition signifie la distance restante le long de X/Y jusqu'au point, la hauteur est la différence absolue par rapport à son Z ; écoulé et tous les self.* fonctionnent comme d'habitude. Les champs target.* ne sont pas valides : le point n'a pas de HP, de corps ou de statut. Essayer de les transmettre provoque une erreur de script jusqu'à ce que l'ancien mode soit remplacé.
- Les conditions sont vérifiées avant le premier itinéraire, lors de son calcul et pendant le déplacement du personnage. Le déclenchement de n'importe quelle condition supprime la tâche et annule le chemin qui lui appartient. La fréquence et le traitement des grandes listes sont les mêmes que pour suivre un caractère ; les étapes déjà envoyées au serveur peuvent se terminer.
- La tâche de coordonnées se termine lorsque le point est atteint ou lorsque la recherche et le mouvement échouent/se terminent sans l'atteindre. Les tentatives infinies vers un point inaccessible ne sont pas déclenchées. Les recalculs internes normaux de Pathfinder pour les obstacles sont conservés. Une fois terminé, quitter l'emplacement ne reprend pas la tâche.
- Si Pathfinder a déjà envoyé les dernières étapes et terminé le chemin, mais que ces étapes sont toujours en cours d'exécution/en attente de confirmation, la tâche continue de vérifier les conditions. La file d'attente des étapes envoyées elle-même n'est pas effacée : elle doit être traitée par le mécanisme normal de déplacement et de confirmation du serveur.
- La liste peut être assemblée via List.Add à DO ... fin de boucle ou FOR puis transmise une fois à checks.ToArray() comme dernier argument du formulaire approprié. Il n'est pas nécessaire d'appeler à nouveau Follow à chaque itération : cela remplace le mode et réinitialise les temps écoulés. Le nombre de lignes n'est pas limité à un petit nombre, mais l'ensemble des champs pris en charge est limité aux champs répertoriés ci-dessus.
- Après 2000 ms sans changer les X/Y/Z du joueur, mobile-Follow peut redemander le chemin vers la cible stationnaire. La vérification est effectuée uniquement lorsque la prochaine échéance arrive, en dehors de la recherche, après la libération de Player.Steps et de la file d'attente Walker, et lorsque l'étape suivante est autorisée. Il n’y a aucun coût à avancer lentement et à attendre les confirmations ; Les étapes envoyées ne sont pas effacées. Coordonner Follow ne déclenche pas une telle répétition externe sans fin : la restauration de son chemin est gérée par le Pathfinder limité.
- Le Pathfinder général stocke jusqu'à 8 interdictions directionnelles temporaires X/Y/Z pendant 2000 ms, uniquement en cas de mouvement rejeté de la requête active correspondante. La rotation, la séquence inconnue, la resynchronisation et la demande ancienne/étrangère ne créent pas une telle interdiction. Une nouvelle requête externe et la perte du contexte de la carte/du lecteur les effacent. La recherche de géométrie chargée tente de contourner la transition ; il ne s'agit pas de connaître tous les obstacles du serveur. Sans changer les X/Y/Z du lecteur, jusqu'à 8 recalculs internes sont autorisés avec une pause d'au moins 40 ms. Il n'y a pas de parcours complet ou ce budget est épuisé - le parcours se termine. La tâche de coordination se termine ensuite après avoir traité les étapes soumises ; mobile-Follow peut réessayer en raison de son retard.
- Le contrôleur compare le numéro de sa propre demande de mouvement, et non le fait AutoWalking : la fin naturelle du chemin n'est pas considérée comme une commande étrangère. StopOwnedPath transfère le numéro stocké vers StopAutoWalkIfRequestGeneration. La nouvelle requête externe met fin à l'ancien Follow ; l'arrêter n'annule pas le nouvel itinéraire de quelqu'un d'autre.

<a name="uo-follow-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-follow-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-exécuter-après-la-dernière-cible---script-direct"></a>
#### 1. Exécuter après la dernière cible - script direct

**Paramètres et déroulement de l’exécution :**

- leader — serial de la dernière cible. L'unité confirme l'acceptation du régime, pas l'arrivée. Après la fin de la méthode, le mode continue de fonctionner jusqu'à ce que la cible s'arrête/perde.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-éloignez-vous-de-trois-cases-puis-arrêtez-vous---fonction-de-script"></a>
#### 2. Éloignez-vous de trois cases, puis arrêtez-vous - fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait est mesuré en millisecondes. Follow(0) désactive le mode de suivi général ; les mouvements ultérieurs de la cible ne provoquent plus de mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-limiter-le-temps-de-trajet-et-garantir-son-extinction---classe-de-scénario"></a>
#### 3. Limiter le temps de trajet et garantir son extinction - classe de scénario

**Paramètres et déroulement de l’exécution :**

- distance=2, course=true ; attentes maximales de 20 sur 500 ms. Exists vérifie la présence d'un objet, mais pas l'accessibilité du chemin. `finally` arrête le mode pendant une sortie/erreur normale ; L'annulation d'urgence du propriétaire est également gérée par le client.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-arrêtez-vous-par-distance-votre-hp-ou-votre-heure---script-direct"></a>
#### 4. Arrêtez-vous par distance, votre HP ou votre heure - script direct

**Paramètres et déroulement de l’exécution :**

- Arrêt pour TOUTE condition : la cible est plus loin que les cellules 12 OU notre HP pas plus de 40% OU 30 secondes se sont écoulées. Ce n'est pas AND. StopWhen est donné dans son intégralité, il peut être inclus dans Include. L’un signifie l’acceptation, pas l’arrivée.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-ajouter-des-conditions-via-une-liste-sans-taille-prédéfinie---fonction-script"></a>
#### 5. Ajouter des conditions via une liste sans taille prédéfinie - fonction script

**Paramètres et déroulement de l’exécution :**

- On s'arrête si la cible a disparu/est morte/n'est plus Allié, qu'il ne reste plus que 5 d'endurance, ou que la différence en Z a dépassé 16. false signifie marcher. ToArray transmet une liste de lignes de condition ; la taille n'est pas précisée à l'avance. Si la cible n'est plus Allié, le mouvement ne commencera pas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-suivez-jusquà-lapproche-puis-désactivez-complètement-le-mode---classe-de-scénario"></a>
#### 6. Suivez jusqu'à l'approche, puis désactivez complètement le mode - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Distance maintenue 1, condition d'arrêt <=3 ; vérifier toutes les 250 ms peut remarquer une réalisation retardée. Le délai d'attente ms 15000 ne permet pas un suivi indéfiniment. Renvoyer Follow signifie toujours acceptation, sans atteindre trois cases.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-collecte-des-conditions-dans-do--fin-de-cycle--arrêt-au-statut-5-ou-6---script-direct"></a>
#### 7. Collecte des conditions dans DO ... fin de cycle : arrêt au statut 5 ou 6 - script direct

**Paramètres et déroulement de l’exécution :**

- while collecte une condition distincte pour chaque élément de statuts. Arrêtez-vous au statut 5 OU 6, possédez HP <=40% OU après 30000 ms. Les statuts vides ignoreront la boucle, mais les deux conditions suivantes resteront. Ajoutez de nouvelles lignes jusqu'à Follow ; une modification ultérieure de la liste ne modifie pas la copie déjà installée. Pour la vérification des antécédents, le corps de la boucle n’a pas besoin d’être répété.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-expressions-propres-à-la-fin-de-la-boucle-until-et-un-arrêt-obligatoire-à-enfin---fonction-script"></a>
#### 8. Expressions propres à la fin de la boucle UNTIL et un arrêt obligatoire à Enfin - fonction script

**Paramètres et déroulement de l’exécution :**

- StopEscort(leader, startedAt) renvoie bool-compatible 1/0 : cible au-delà de 12 cellules OU propre HP <=30 OU 30 secondes se sont écoulées. Ajouter || (une autre_condition); Pour une combinaison obligatoire de deux contrôles, utilisez (conditionA && conditionB). Inconnu HP peut être lu comme 0 ; l'exemple refuse alors de démarrer. Pendant que le script est en cours d'exécution, il vérifie les expressions environ toutes les 250 ms ; la pause du script met ces vérifications en pause. Enfin, distribue un arrêt en sortie/erreur normale ; L'annulation du propriétaire est également suivie par le client. Si la cible a disparu et que le client a déjà arrêté Follow, cette boucle se terminera selon ses propres conditions, au plus tard au contrôle du timeout. Pour travailler après la fin de la méthode, utilisez le quatrième argument, comme dans les exemples précédents.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-exécuter-vers-exact-x-y-z---classe-de-script"></a>
#### 9. Exécuter vers Exact X, Y, Z - Classe de script

**Paramètres et déroulement de l’exécution :**

- Cinq arguments : X=1445, Y=1690, Z=0, tolérance X/Y=0, run. Le retour 1 signifie acceptation et non arrivée déjà effectuée. Une fois sur place, la tâche s'éteindra complètement. Pour arrêter manuellement plus tôt, appelez UO.Follow(0).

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-jusquà-un-point-avec-un-arrêt-selon-votre-hp-paralysie-ou-temps---un-script-direct"></a>
#### 10. Jusqu'à un point avec un arrêt selon votre HP, paralysie ou temps - un script direct

**Paramètres et déroulement de l’exécution :**

- À HP <=40%, paralysie, ou après 30 secondes, le client arrête son chemin actuel. Sinon, la tâche se terminera dans deux cellules X/Y de (1445,1690), strictement à Z=0. Les contrôles se poursuivent à la fois pendant la recherche de chemin et pendant le déplacement ; Il ne s'agit pas d'un contrôle unique avant le départ. target.* ne s’applique pas ici.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-aller-au-but-mais-mettre-fin-à-lescorte-trois-cellules-avant-cest-une-fonction-du-script"></a>
#### 11. Aller au but, mais mettre fin à l'escorte trois cellules avant, c'est une fonction du script

**Paramètres et déroulement de l’exécution :**

- distance=0 dans l'appel spécifie une arrivée exacte, mais la condition distance<=3 termine la tâche plus tôt, lorsque le prochain contrôle remarque une telle distance. false signifie marcher. La différence Z>16 ou 20000 ms arrête également la tâche. La direction ne garantit pas la praticabilité ; remplacez le décalage par votre point d'itinéraire.

<a name="uo-follow-vitesse-de-conduite-standard"></a>
### Vitesse de conduite standard

Intervalle minimum de pas : marche - marche 400 ms, course 200 ms ; équitation - marche 200 ms, course 100 ms.

Il s'agit de limites client standard et non de paramètres automatiquement définis pour votre partition. La vitesse du serveur et les modes de vol sont comptés séparément. Les minuteries de script peuvent ralentir le mouvement, mais ne réduisent pas ces limites.

Les étapes, les itinéraires, Follow, les commandes souris/touches et la carte utilisent la file d'attente partagée du personnage. Le remplacement de l'itinéraire, le virage ou l'ajustement de la position par le serveur n'annule pas la pause restante après la demande d'étape. Après le délai, il n'y a pas de rafale rapide pour compenser les images perdues. L’attente de confirmation, les obstacles et une mauvaise communication peuvent ralentir le mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

---

<a name="uo-getdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="uo-getdir-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetDir();
int UO.GetDir(object? arg0);
```

Lit la direction du caractère à partir du modèle client.

<a name="uo-getdir-paramètres"></a>
### Paramètres

- `id` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : serial nombre/chaîne hexadécimale, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Avant de lire un autre objet, vérifiez UO.Exists ; un nom inconnu n'ouvre pas la portée.

<a name="uo-getdir-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="uo-getdir-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-getdir-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getdir-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="uo-getdir-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="uo-getdir-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdir-3-lire-la-propriété-de-lobjet-sélectionné---classe-de-script"></a>
#### 3. Lire la propriété de l'objet sélectionné - classe de script

**Paramètres et déroulement de l’exécution :**

- L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n'est pas transféré ici.
- Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point mondial.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDir("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getdirection"></a>
## UO.GetDirection

[Українська](UO-Topic-movement#uo-getdirection) · [Русский](RU-UO-Topic-movement#uo-getdirection) · [English](EN-UO-Topic-movement#uo-getdirection) · [Deutsch](DE-UO-Topic-movement#uo-getdirection) · [Français](FR-UO-Topic-movement#uo-getdirection) · [Italiano](IT-UO-Topic-movement#uo-getdirection) · [Español](ES-UO-Topic-movement#uo-getdirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdirection) · [日本語](JA-UO-Topic-movement#uo-getdirection) · [한국어](KO-UO-Topic-movement#uo-getdirection)

<a name="uo-getdirection-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? arg0);
```

Lit la direction du caractère à partir du modèle client.

<a name="uo-getdirection-paramètres"></a>
### Paramètres

- `ObjID` — Objet facultatif uniquement dans les formes à paramètre unique spécifiées : serial nombre/chaîne hexadécimale, "self", "lasttarget" ou nom AddObject. Ce n'est pas graphic/type. Sans argument, son propre caractère est lu. Avant de lire un autre objet, vérifiez UO.Exists ; un nom inconnu n'ouvre pas la portée.

<a name="uo-getdirection-valeur-de-retour"></a>
### Valeur de retour

int — direction mobile sans bit d'exécution : 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Pour un mobile inconnu, 0 est renvoyé, ce qui signifie également le nord.

<a name="uo-getdirection-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-getdirection-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getdirection-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="uo-getdirection-1-afficher-la-valeur-actuelle-de-votre-personnage---script-direct"></a>
#### 1. Afficher la valeur actuelle de votre personnage - script direct

**Paramètres et déroulement de l’exécution :**

- L'appel sans arguments fait référence à self. La direction du personnage est stockée en valeur.
- Convert.ToString convertit le nombre à sortir et ne change pas la signification du résultat.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="uo-getdirection-2-utiliser-la-valeur-dans-la-validation-de-lapplication---fonction-de-script"></a>
#### 2. Utiliser la valeur dans la validation de l'application - Fonction de script

**Paramètres et déroulement de l’exécution :**

- La valeur est lue une fois sans aucun argument. La direction du caractère est utilisée dans le calcul ou la condition affichée.
- Les seuils numériques sont des exemples de conditions de script et non de nouvelles limites client. Le champ stocke les unités de serveur et les restrictions décrites ci-dessus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdirection-3-lire-la-propriété-de-lobjet-sélectionné---classe-de-script"></a>
#### 3. Lire la propriété de l'objet sélectionné - classe de script

**Paramètres et déroulement de l’exécution :**

- L'argument unique sélectionne l'objet lasttarget ; son serial doit être connu du client. Graphic/type n'est pas transféré ici.
- Les données d'un autre objet peuvent être inconnues même si Exists est positif. Pour les coordonnées d'un article dans un sac, la position du conteneur est obtenue et non le point mondial.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDirection("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="uo-getpatharray-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Renvoie le chemin depuis la position actuelle du personnage vers X/Y sans effectuer de déplacement.

<a name="uo-getpatharray-paramètres"></a>
### Paramètres

- `Xdst` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `x` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `Ydst` — Coordonnée mondiale Y de la destination, 0..65535.
- `y` — Coordonnée mondiale Y de la destination, 0..65535.
- `Optimized` - true permet les transitions diagonales ; false laisse quatre directions droites sous cette forme compatible. Ceci est différent de la signification optimisée de MoveXY.
- `Accuracy` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.

<a name="uo-getpatharray-valeur-de-retour"></a>
### Valeur de retour

Tableau d'enregistrements `[x,y,z]`, chaque champ est int. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre d'étapes est ArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau vide `[]` signifie que le chemin valide complet n'est pas obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

<a name="uo-getpatharray-comportement"></a>
### Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour exécuter, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- Pas plus de 4096 nœuds ouverts et pas plus de 4096 étapes. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections.
- Dans le client, le calcul est divisé en parties allant jusqu'à 32 nœuds avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes d'exécution au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l’intérieur d’un mur comme position de départ valide.
- La carte actuelle, la source X/Y/Z et la cible Z sont extraites du personnage. Tolérance Z=255. Il n'y a pas de filtres mobiles/statiques supplémentaires ni d'autorisation pour les portes fermées sous forme de quatre arguments.

<a name="uo-getpatharray-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getpatharray-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray-1-découvrez-le-nombre-détapes---script-direct"></a>
#### 1. Découvrez le nombre d'étapes - script direct

**Paramètres et déroulement de l’exécution :**

- Xdst - cinq cellules à l'est ; Ydst ancien; Optimisé=true ; Précision=0.
- le nombre inclut le point de départ. La soustraction 1 n'est effectuée qu'après avoir vérifié un tableau non vide.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-2-énumérer-les-coordonnées-de-litinéraire---fonction-de-script"></a>
#### 2. Énumérer les coordonnées de l'itinéraire - fonction de script

**Paramètres et déroulement de l’exécution :**

- Cible 1445/1690 ; Optimized=false exclut les diagonales ; Accuracy=1 résout la cellule la plus proche dans le carré de tolérance.
- point[0]/[1]/[2] - X/Y/Z. Ce n'est pas un type graphic, serial ou surface.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-3-vérifier-le-chemin-avant-la-commande-de-déplacement-individuel---classe-de-script"></a>
#### 3. Vérifier le chemin avant la commande de déplacement individuel - Classe de script

**Paramètres et déroulement de l’exécution :**

- La première équipe ne compte que le chemin. Le second vérifie/exécute à nouveau le mouvement, callback=0, timeout=5000.
- Si vous avez juste besoin d'y aller, le GetPathArray préliminaire est facultatif et ajoute du travail.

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
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="uo-getpatharray3d-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Calcule un tableau du chemin complet entre deux points dans le monde avec contrôle de la hauteur et filtres supplémentaires.

<a name="uo-getpatharray3d-paramètres"></a>
### Paramètres

- `startX` — Monde initial X, 0..65535.
- `startY` — Monde initial Y, 0..65535.
- `startZ` — Hauteur initiale -128..127.
- `finishX` — Ciblez le monde X, 0..65535.
- `finishY` — Ciblez le monde Y, 0..65535.
- `finishZ` — Hauteur cible -128..127.
- `map` — Numéro de la carte actuellement chargée, par exemple UO.WorldNum(). L'autre carte donne un tableau vide comprenant la correspondance X/Y/Z.
- `accuracyXY` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.
- `accuracyZ` — Tolérance de hauteur : abs (Z réel - Z requis), limité par 0..255. Zéro nécessite une altitude précise ; 255 désactive virtuellement la limite Z.
- `run` - Indicateur d'exécution compatible requis. La requête ne bouge rien ; sous cette forme, Optimisé est toujours true, donc l'exécution ne modifie pas la séquence de cellules ni le nombre d'étapes.
- `maxSteps` — Limite facultative du nombre de bords de chemin, sans point de départ. 0/négatif/absent utilise la limite générale 4096. Les cellules sont considérées ici, contrairement aux changements observés dans NewMoveXY.
- `maxDistance` — Limite facultative de la distance initiale max(abs(dx),abs(dy)) jusqu'à la cible. 0/absence le désactive. Il ne s'agit pas de l'écart autorisé lors du parcours ni de la longueur du chemin trouvé.
- `avoidMobiles` - true exclut les caractères chargés X/Y, sauf self, par instantané au début de l'appel ; La hauteur de ce filtre n'est pas prise en compte. La valeur par défaut est false. Le contrôle normal de dédouanement du client s’applique toujours.
- `avoidStatics` - true exclut une cellule avec toute entrée statique, même traversable ou à une hauteur différente. La valeur par défaut est false. Il s’agit d’un filtre strict, et pas seulement d’une interdiction des murs infranchissables.
- `allowDoors` - true permet un chemin provisoire à travers une tuile de porte trouvée, même si la porte fermée échoue au contrôle normal. La valeur par défaut est false. La porte ne s'ouvre pas ; l'accès, le Z et la perméabilité doivent être à nouveau vérifiés en cours d'exécution.
- `allowDiagonal` - true/absent autorise huit directions avec vérification d'angle ; false - seulement quatre directions vers l'avant.

<a name="uo-getpatharray3d-valeur-de-retour"></a>
### Valeur de retour

Tableau d'enregistrements `[x,y,z]`, chaque champ est int. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre d'étapes est ArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau vide `[]` signifie que le chemin valide complet n'est pas obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

<a name="uo-getpatharray3d-comportement"></a>
### Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour exécuter, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- Pas plus de 4096 nœuds ouverts et pas plus de 4096 étapes. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections.
- Dans le client, le calcul est divisé en parties allant jusqu'à 32 nœuds avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes d'exécution au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l’intérieur d’un mur comme position de départ valide.

<a name="uo-getpatharray3d-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getpatharray3d-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray3d-1-chemin-à-même-hauteur-avec-tolérance-précise---script-direct"></a>
#### 1. Chemin à même hauteur avec tolérance précise - script direct

**Paramètres et déroulement de l’exécution :**

- Les trois premières valeurs sont les X/Y/Z d'origine ; les trois suivants sont le but.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 nécessitent une position précise. run=false ne déclenche pas la marche.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray3d-2-tous-les-paramètres-avec-des-filtres-sont-une-fonction-de-script"></a>
#### 2. Tous les paramètres avec des filtres sont une fonction de script

**Paramètres et déroulement de l’exécution :**

- Cible 1445/1690/20 ; accuracyXY=1, accuracyZ=2; run=true reste un indicateur de compatibilité.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Le tableau est peut-être vide.
- Le dégagement des portes est une hypothèse de planification ; il n'y a aucune garantie d'ouverture et de passage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getpatharray3d-3-lire-le-dernier-point-atteint---classe-de-script"></a>
#### 3. Lire le dernier point atteint - Classe de script

**Paramètres et déroulement de l’exécution :**

- accuracyXY=2/accuracyZ=5 résolvent le point approprié le plus proche ; maxSteps=100.
- last est la dernière entrée du plan, pas la position actuelle du personnage. L'équipe ne le bouge pas.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="uo-getrun-signatures-c"></a>
### Signatures C#

```csharp
int UO.GetRun();
int UO.GetRun(object? arg0);
```

Vérifie le drapeau en marche dans la dernière direction connue du mobile.

<a name="uo-getrun-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou le nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. GetRun a également la forme GetRun() pour self.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou le nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. GetRun a également la forme GetRun() pour self.
- `MobID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou le nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. GetRun a également la forme GetRun() pour self.

<a name="uo-getrun-valeur-de-retour"></a>
### Valeur de retour

int 1 - mobile chargé a l'attribut Direction.Running. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-getrun-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

<a name="uo-getrun-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getrun-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="uo-getrun-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-getrun-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ Direction.Running. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getrun-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="uo-getrunmounttimer-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetRunMountTimer();
```

Affiche l'intervalle configuré d'un pas de course d'un cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

<a name="uo-getrunmounttimer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getrunmounttimer-valeur-de-retour"></a>
### Valeur de retour

int de 100 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 100. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

<a name="uo-getrunmounttimer-comportement"></a>
### Comportement

- Le réglage s'applique au mode de conduite. La valeur standard et minimale autorisée est 100 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.

<a name="uo-getrunmounttimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getrunmounttimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrunmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
#### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetRunMountTimer() est appelé sans arguments. delayMs — intervalle de course à cheval ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrunmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
#### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrunmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
#### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 100 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="uo-getrununmounttimer-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetRunUnMountTimer();
```

Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

<a name="uo-getrununmounttimer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getrununmounttimer-valeur-de-retour"></a>
### Valeur de retour

int de 200 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 200. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

<a name="uo-getrununmounttimer-comportement"></a>
### Comportement

- Le réglage s'applique au mode marche. La valeur standard et minimale autorisée est 200 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.

<a name="uo-getrununmounttimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getrununmounttimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrununmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
#### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetRunUnmountTimer() est appelé sans arguments. delayMs - intervalle de course à pied ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrununmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
#### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrununmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
#### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 200 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="uo-getwalkmounttimer-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetWalkMountTimer();
```

Affiche l'intervalle configuré d'un pas de marche à cheval en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

<a name="uo-getwalkmounttimer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getwalkmounttimer-valeur-de-retour"></a>
### Valeur de retour

int de 200 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 200. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

<a name="uo-getwalkmounttimer-comportement"></a>
### Comportement

- Le réglage s'applique au mode de conduite. La valeur standard et minimale autorisée est 200 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-getwalkmounttimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getwalkmounttimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
#### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetWalkMountTimer() est appelé sans arguments. delayMs — intervalle de marche à cheval ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
#### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
#### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 200 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="uo-getwalkunmounttimer-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Affiche l'intervalle configuré d'un pas de marche en millisecondes. Utile pour vérifier le mode, estimer le timing et enregistrer le réglage avant de ralentir temporairement.

<a name="uo-getwalkunmounttimer-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-getwalkunmounttimer-valeur-de-retour"></a>
### Valeur de retour

int de 400 à 2000 inclus - intervalle configuré en millisecondes. La valeur par défaut est 400. Il s'agit du nombre de fois, pas de true/false, ni de ID, et non du nombre de cellules passées.

<a name="uo-getwalkunmounttimer-comportement"></a>
### Comportement

- Le réglage s'applique au mode marche. La valeur standard et minimale autorisée est 400 ms ; la limite supérieure est 2000 ms. Les trois autres modes ont des paramètres distincts.
- Il s'agit de l'intervalle de mouvement local du personnage, et non du ping, du FPS, du délai d'attente de recherche de chemin ou de la durée mesurée des étapes du serveur. Augmenter le nombre ralentit le mouvement ; diminuer en dessous de l'intervalle standard n'accélère pas l'envoi des paquets.
- L'équipe elle-même ne commence pas à bouger, ne monte pas sur la monture et ne change pas le mode marche/course. Le mode est sélectionné pendant la conduite ; le mode de vitesse et le vol spécifiés par le serveur sont également pris en compte par le client.
- Le paramétrage est général pour le déplacement de ce client : il peut être utilisé par le contrôle manuel, la carte d'itinéraire et d'autres scripts. En le modifiant temporairement, conserver la valeur précédente et la restaurer après l'opération ; ne changez pas un mode en même temps à partir de plusieurs procédures.
- Les pas de virage et de déviation sont différents des mouvements normaux. La confirmation du serveur, les retards de communication et les obstacles peuvent augmenter le temps réel. Le client n'envoie pas une série d'étapes accélérées pour rattraper les images manquantes.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-getwalkunmounttimer-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-getwalkunmounttimer-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkunmounttimer-1-vérifier-lintervalle-actuel---script-direct"></a>
#### 1. Vérifier l'intervalle actuel - script direct

**Paramètres et déroulement de l’exécution :**

- UO.GetWalkUnmountTimer() est appelé sans arguments. delayMs — intervalle de marche ; les autres modes ne sont pas mesurés ici.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkunmounttimer-2-estimer-la-contribution-des-retards-sur-un-itinéraire-court---fonction-scénario"></a>
#### 2. Estimer la contribution des retards sur un itinéraire court - fonction scénario

**Paramètres et déroulement de l’exécution :**

- steps=5 est le nombre d'étapes à évaluer, pas un paramètre de commande. La multiplication donne uniquement la contribution des délais configurés ; il ne s'agit pas d'une promesse d'heure d'arrivée ou d'un délai d'attente d'itinéraire.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkunmounttimer-3-supprimer-le-ralentissement-précédemment-ajouté---classe-de-script"></a>
#### 3. Supprimer le ralentissement précédemment ajouté - classe de script

**Paramètres et déroulement de l’exécution :**

- précédent est comparé à 400 ms. L'intervalle standard est défini, les trois autres modes sont enregistrés. Le personnage ne bouge pas du défi lui-même.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="uo-ismoving-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsMoving();
```

Vérifie le mouvement de votre personnage.

<a name="uo-ismoving-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-ismoving-valeur-de-retour"></a>
### Valeur de retour

int bool (1/0) : 1 - Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de l'atteinte d'un objectif ou du nombre d'étapes.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-ismoving-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-ismoving-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-ismoving-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="uo-ismoving-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. actif — numéro 1 ou 0 ; Le texte du message sert d'exemple de traitement de branchement.
- 1 - Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de l'atteinte d'un objectif ou du nombre d'étapes.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-2-vérifier-la-présence-dun-personnage-est-une-fonction-du-script"></a>
#### 2. Vérifier la présence d'un personnage est une fonction du script

**Paramètres et déroulement de l’exécution :**

- La commande n'a pas d'argument objet : même après Exists(self), elle ne lit que son propre état.
- Exists(self) vérifie la charge du joueur séparément du drapeau demandé. Le monde peut changer entre les contrôles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-3-remarquez-le-changement-détat-sans-attendre-indéfiniment---classe-de-script"></a>
#### 3. Remarquez le changement d'état sans attendre indéfiniment - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans arguments se lisent self ; UO.Wait(500) - faites une pause d'une demi-seconde.
- Deux instantanés de drapeau sont comparés. Les transitions entre les prises de vue peuvent être ignorées ; ce n'est pas un abonnement à tous les événements du serveur.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="uo-isrunning-signatures-c"></a>
### Signatures C#

```csharp
int UO.IsRunning(object? arg0);
```

Vérifie le drapeau en marche dans la dernière direction connue du mobile.

<a name="uo-isrunning-paramètres"></a>
### Paramètres

- `id` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `ObjID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.
- `MobID` — Obligatoire serial/ID d'un objet spécifique : int, chaîne hexadécimale ou alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse ou nom AddObject. Ce n'est pas graphic/type. Le nom non spécifié se résout en 0 ; la commande n'ouvre aucune nouvelle cible. L'argument est requis; pour vous-même, passez self.

<a name="uo-isrunning-valeur-de-retour"></a>
### Valeur de retour

int 1 - mobile chargé a l'attribut Direction.Running. int 0 - l'attribut est manquant, l'objet n'est pas mobile, inconnu ou supprimé. Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-isrunning-comportement"></a>
### Comportement

- Le modèle client local est lu ; Il n'y a aucune requête au serveur, pas d'attente ni de déplacement.
- Le résultat fait référence au moment de la lecture. Après UO.Wait ou une autre action, l'objet et ses drapeaux peuvent changer.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

<a name="uo-isrunning-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-isrunning-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="uo-isrunning-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- L'argument self sélectionne explicitement son caractère. état - 1/0 uniquement.
- Le dernier drapeau en marche peut être conservé après l'arrêt. Il ne s'agit pas de l'activité du parcours, ni de la vitesse ou du nombre de pas restants. Pour déplacer self, utilisez également Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-isrunning-2-vérifier-le-mobile-sélectionné---fonction-de-script"></a>
#### 2. Vérifier le mobile sélectionné - fonction de script

**Paramètres et déroulement de l’exécution :**

- IsNpc exclut le sujet et l'objet inconnu. target stocke un seul serial plutôt qu'une référence en direct à un lasttarget changeant.
- Le résultat fait référence au champ Direction.Running. Les données ne sont mises à jour qu'une fois que le client a reçu l'état approprié.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isrunning-3-comparez-létat-avant-et-après-la-pause---classe-de-script"></a>
#### 3. Comparez l'état avant et après la pause - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(500) — pause en millisecondes. Après cela, il est vérifié séparément que mobile existe toujours.
- Deux photographies sont comparées. Des modifications intermédiaires peuvent être manquées, et il ne s'agit pas d'un abonnement continu aux événements du serveur.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="uo-laststepquseddoor-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Lit ou modifie manuellement l'indicateur de tentative d'ouverture de porte de la dernière commande StepQ.

<a name="uo-laststepquseddoor-paramètres"></a>
### Paramètres

- `value` — Entier facultatif. Exactement ce numéro est stocké avec l'argument ; sans argument, la lecture est effectuée.

<a name="uo-laststepquseddoor-valeur-de-retour"></a>
### Valeur de retour

int — marque enregistrée. L'habituel StepQ le réinitialise à 0 et, lorsque moveOpenDoor est activé, enregistre le résultat de TryOpenDoorForStep : 1 si une tentative est détectée, 0 sinon. Le formulaire manuel autorise d'autres numéros. Il ne s'agit pas d'une porte serial ni d'une confirmation de son ouverture.

<a name="uo-laststepquseddoor-comportement"></a>
### Comportement

- Le contrôle ne lit pas l'état de la porte sur le serveur. L'appel de secours OpenDoor ne modifie pas le top zéro.
- Si StepQ échoue prématurément en raison de la connexion/endurance, la réinitialisation n'est pas encore effectuée, donc la valeur précédente peut rester.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-laststepquseddoor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-laststepquseddoor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-laststepquseddoor-1-marque-de-lecture---script-direct"></a>
#### 1. Marque de lecture - script direct

**Paramètres et déroulement de l’exécution :**

- Sans arguments, le numéro stocké est lu.
- Ne l'utilisez pas comme ID pour UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="uo-laststepquseddoor-2-réinitialiser-avant-de-tenter-une-fonction-étape-script"></a>
#### 2. Réinitialiser avant de tenter une fonction étape-script

**Paramètres et déroulement de l’exécution :**

- value=0 efface la marque précédente. direction=2 — E; run=false.
- Le résultat StepQ et la marque de porte ont des significations différentes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="uo-laststepquseddoor-3-enregistrer-et-restaurer-la-marque---classe-de-script"></a>
#### 3. Enregistrer et restaurer la marque - Classe de script

**Paramètres et déroulement de l’exécution :**

- précédent : valeur enregistrée.
- La récupération manuelle n'effectue aucune action sur la porte.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

---

<a name="uo-move"></a>
## UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-signatures-c"></a>
### Signatures C#

```csharp
int UO.Move();
```

Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.

<a name="uo-move-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-move-valeur-de-retour"></a>
### Valeur de retour

int 1 — Pathfinder est actif ou des étapes restent dans la file d'attente d'animation des personnages ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Il ne s'agit pas du nombre de pas, du résultat de l'atteinte d'un objectif précédent ou du signe de tenir la souris.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-move-comportement"></a>
### Comportement

- La commande lit uniquement l'état. Si le résultat est différent de zéro, le timer compatible TicksAnim est mis à jour. Les étapes demandées par la souris/les touches sont également comptées tant qu'elles restent dans la file d'attente.
- Pour arrêter l'itinéraire automatique, utilisez MoverStop. MoveOff contrôle d'autres étapes du clavier.

<a name="uo-move-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-move-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-afficher-létat---script-direct"></a>
#### 1. Afficher l'état - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- 0 ne prouve pas que l'objectif a été atteint : le parcours aurait pu être annulé.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-attendre-larrêt-de-manière-illimitée---fonction-de-script"></a>
#### 2. Attendre l'arrêt de manière illimitée - fonction de script

**Paramètres et déroulement de l’exécution :**

- 100 attend plus de 50 ms définit la limite approximative de 5 secondes.
- L'exécution de cette vérification ne démarre ni n'arrête le mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-arrêter-la-route-active---classe-de-script"></a>
#### 3. Arrêter la route active - Classe de script

**Paramètres et déroulement de l’exécution :**

- Move() vérifie l'activité, MoverStop() supprime la route.
- Les paquets déjà envoyés peuvent toujours être confirmés par le serveur.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-moveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="uo-moveoff-signatures-c"></a>
### Signatures C#

```csharp
void UO.MoveOff();
```

Désactive les étapes clés PMove compatibles.

<a name="uo-moveoff-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-moveoff-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="uo-moveoff-comportement"></a>
### Comportement

- Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : NewMoveXY, MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- MoveOff n'arrête pas un Pathfinder déjà en cours d'exécution ; cela nécessite MoverStop.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-moveoff-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moveoff-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="uo-moveoff-1-modifier-la-résolution-des-étapes-clés---script-direct"></a>
#### 1. Modifier la résolution des étapes clés - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- L'indicateur PMove est modifié, sans valeur de retour.

```csharp
UO.MoveOff();
```

<a name="uo-moveoff-2-autoriser-explicitement-le-prochain-pmove---fonction-de-script"></a>
#### 2. Autoriser explicitement le prochain PMove - fonction de script

**Paramètres et déroulement de l’exécution :**

- MoveOn active les étapes clés avant PMove ; MoveOff s'éteint après son achèvement normal.
- Ce sont des commandes séquentielles ; un indicateur désactivé ne signifie pas un arrêt d'urgence pour toutes les procédures.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveoff-3-désactivez-les-étapes-et-supprimez-litinéraire-automatique-séparément---classe-de-script"></a>
#### 3. Désactivez les étapes et supprimez l'itinéraire automatique séparément - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux équipes contrôlent des mécanismes de mouvement différents.
- Move() lit l'itinéraire automatique ; ne considérez pas cela comme un test de MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

---

<a name="uo-moveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="uo-moveon-signatures-c"></a>
### Signatures C#

```csharp
void UO.MoveOn();
```

Active les étapes clés PMove compatibles.

<a name="uo-moveon-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-moveon-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="uo-moveon-comportement"></a>
### Comportement

- Modifie l'indicateur MoveEnabled dans l'état d'exécution. Il ne s'agit pas d'un verrouillage de caractères universel : NewMoveXY, MoveXYZ, Step et la souris ne sont pas contrôlés par ce flag.
- MoveOff n'arrête pas un Pathfinder déjà en cours d'exécution ; cela nécessite MoverStop.
- Dans un hôte client standard, ces données d'état sont extraites du gestionnaire GetPersistentState et sont communes aux scripts/chat/macros du même monde/profil, et n'appartiennent pas à un seul script. Un autre processus ou un InjectionRuntimeState apparemment séparé a un état différent. Charger/effacer un profil peut le remplacer ; Les serial enregistrés sont toujours comparés au monde chargé.

<a name="uo-moveon-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moveon-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="uo-moveon-1-modifier-la-résolution-des-étapes-clés---script-direct"></a>
#### 1. Modifier la résolution des étapes clés - Script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- L'indicateur PMove est modifié, sans valeur de retour.

```csharp
UO.MoveOn();
```

<a name="uo-moveon-2-autoriser-explicitement-le-prochain-pmove---fonction-de-script"></a>
#### 2. Autoriser explicitement le prochain PMove - fonction de script

**Paramètres et déroulement de l’exécution :**

- MoveOn active les étapes clés avant PMove ; MoveOff s'éteint après son achèvement normal.
- Ce sont des commandes séquentielles ; un indicateur désactivé ne signifie pas un arrêt d'urgence pour toutes les procédures.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveon-3-restaurer-le-déplacement-de-clé-avant-pmove---classe-de-script"></a>
#### 3. Restaurer le déplacement de clé avant PMove - Classe de script

**Paramètres et déroulement de l’exécution :**

- MoveOn active les étapes clés PMove compatibles et ne renvoie pas de valeur. Le résultat du mouvement est vérifié par les coordonnées ; MoveOn ne contrôle pas tous les modes de déplacement.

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

---

<a name="uo-movexy"></a>
## UO.MoveXY

[Українська](UO-Topic-movement#uo-movexy) · [Русский](RU-UO-Topic-movement#uo-movexy) · [English](EN-UO-Topic-movement#uo-movexy) · [Deutsch](DE-UO-Topic-movement#uo-movexy) · [Français](FR-UO-Topic-movement#uo-movexy) · [Italiano](IT-UO-Topic-movement#uo-movexy) · [Español](ES-UO-Topic-movement#uo-movexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexy) · [日本語](JA-UO-Topic-movement#uo-movexy) · [한국어](KO-UO-Topic-movement#uo-movexy)

<a name="uo-movexy-signatures-c"></a>
### Signatures C#

```csharp
dynamic UO.MoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Déplace le personnage vers X/Y avec cinq paramètres requis et attend le résultat.

<a name="uo-movexy-paramètres"></a>
### Paramètres

- `Xdst` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `x` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `Ydst` — Coordonnée mondiale Y de la destination, 0..65535.
- `y` — Coordonnée mondiale Y de la destination, 0..65535.
- `Optimized` - true - mode normal de recherche et de vérification du chemin à suivre ; false - heuristique réduite et vérification du pas le plus proche. false ne désactive pas l'évitement d'obstacles.
- `Accuracy` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.
- `Running` - true/1 - requête d'exécution, false/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.

<a name="uo-movexy-valeur-de-retour"></a>
### Valeur de retour

int 1 - à la fin du contrôle le personnage est dans la tolérance donnée X/Y/Z, y compris lorsqu'il y était déjà avant le défi. int 0 - coordonnées invalides, échec de lancement, point non atteint ou condition d'arrêt déclenchée. Ce n'est pas le nombre d'étapes ou serial ; En cas d'annulation d'urgence, la procédure est interrompue au lieu de revenir normalement 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-movexy-comportement"></a>
### Comportement

- La route A* complète est construite avant la première étape, par courtes portions entre les mises à jour du client. Lorsque Optimized=true les cellules 4 suivantes du chemin sont vérifiées ; lorsque false est le pas le plus proche. Il s'agit d'une vérification du chemin déjà calculé, et non de la distance de l'ensemble de l'itinéraire ni des curseurs de détour lors du déplacement de la souris.
- Une panne du serveur DenyWalk ou un nouvel obstacle demande un recalcul à partir de la position actuelle après avoir terminé la file d'attente des étapes. Le nombre de répétitions et la fréquence des recalculs sont limités ; aucun chemin ne peut terminer le mouvement par 0.
- L'itinéraire appartient à la procédure qui l'a démarré : son arrêt d'urgence annule le trajet automatique restant. Si un autre parcours ou un autre utilisateur a déjà remplacé l'itinéraire, l'annulation du propriétaire précédent n'affecte pas le nouvel itinéraire. Les étapes déjà envoyées ne sont pas rappelées.
- SetBadLocation et SetBadObject sont utilisés comme instantané des interdictions du runtime actuel lorsque la route est démarrée. Ils sont sauvegardés lors de son recalcul interne. La modification ou l'effacement des listes affecte l'itinéraire suivant, plutôt que d'écraser celui déjà en cours.
- Après avoir accepté la demande, l'appel attend sur le fil de script. La recherche et le recalcul initiaux sont effectués sur le flux de jeu par morceaux : un maximum d'expansion de nœud 32 et un budget souple d'environ 1 ms par morceau. Une vérification complexe de cellule ou une lecture de carte peut dépasser ce budget. Entre les portions, le client continue de mettre à jour ; la limite totale de recherche reste 10000 nœuds.
- le délai d'attente est compté une fois la demande acceptée et inclut les parties ultérieures de recherche et de recalcul. stopOnStuck ne considère pas une recherche en cours comme un caractère bloqué ; Une fois la planification terminée, aucun changement de position n'est à nouveau pris en compte. Le 1/0 final vérifie les coordonnées réelles, pas seulement l'état de préparation du chemin.
- Le résultat prend en compte la position locale du client ; une correction ultérieure du serveur est toujours possible. L'exécution de commandes de mouvement concurrentes à partir de différentes routines modifie l'itinéraire global du personnage.
- Les paramètres moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost et moveBetweenTwoCorners affectent les performances. avoidMobiles/openDoors explicite remplacent les valeurs correspondantes pour cet appel.
- Le résultat 0 n'indique pas la cause exacte. Vérifiez les coordonnées, la connexion, l'endurance et le journal ; ne répétez pas le mouvement à l'infini sans UO.Wait et une limite de tentatives.
- La cible Z est prise à l'appel, tolérance Z=255. Pour des restrictions supplémentaires, utilisez NewMoveXY ; pour sélectionner la hauteur - MoveXYZ.
- Le pont principal enregistre le numéro de demande, les instances de joueur/Pathfinder/carte et l'index de la carte. Une nouvelle demande, un changement de contexte ou un refus définitif donne 0 ; la vérification est répétée après la lecture des coordonnées et le dernier rappel. Timeout, maxSteps et callback=0 arrêtent uniquement la requête enregistrée, pas une nouvelle route étrangère. Le Bloqué Temporaire, alors que la récupération est toujours active, ne perd pas la possession : l'attente continue. Pour les ponts hérités externes sans IApiMovementOwnershipBridge, le mécanisme compatible précédent est conservé.
- Le Pathfinder général stocke jusqu'à 8 interdictions directionnelles temporaires X/Y/Z pendant 2000 ms, uniquement en cas de mouvement rejeté de la requête active correspondante. La rotation, la séquence inconnue, la resynchronisation et la demande ancienne/étrangère ne créent pas une telle interdiction. Une nouvelle requête externe et la perte du contexte de la carte/du lecteur les effacent. La recherche de géométrie chargée tente de contourner la transition ; il ne s'agit pas de connaître tous les obstacles du serveur. Sans changer les X/Y/Z du lecteur, jusqu'à 8 recalculs internes sont autorisés avec une pause d'au moins 40 ms. Il n'y a pas de parcours complet ou ce budget est épuisé - le parcours se termine. La tâche de coordination se termine ensuite après avoir traité les étapes soumises ; mobile-Follow peut réessayer en raison de son retard.

<a name="uo-movexy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-movexy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-point-exact-à-pied---script-direct"></a>
#### 1. Point exact à pied - script direct

**Paramètres et déroulement de l’exécution :**

- Xdst - deux cellules à l'est ; Ydst ne change pas.
- Optimisé=true, Précision=0, Running=false. L'appel renvoie le résultat une fois terminé.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-objet-dapproche---fonction-de-script"></a>
#### 2. Objet d'approche - fonction de script

**Paramètres et déroulement de l’exécution :**

- Xdst/Ydst sont lus à partir de l'objet sélectionné ; ce doit être un objet du monde, pas un objet à l'intérieur du conteneur.
- Accuracy=1 vous permet de vous rapprocher ; En cours d'exécution=true. Les hauteurs ne se limitent pas à ce défi.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexy-3-définir-temporairement-lendurance-minimale---classe-de-scénario"></a>
#### 3. Définir temporairement l'endurance minimale - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Remplacez la cible 1445/1690 par la vôtre. Le seuil d'endurance est défini par un paramètre distinct, et non par le sixième paramètre MoveXY.
- Après un retour normal, la valeur d'origine est restaurée. Si un abandon se produit, aucune autre ligne n'est exécutée.

<a name="uo-movexy-vitesse-de-conduite-standard"></a>
### Vitesse de conduite standard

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movexyz"></a>
## UO.MoveXYZ

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-signatures-c"></a>
### Signatures C#

```csharp
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
```

Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.

<a name="uo-movexyz-paramètres"></a>
### Paramètres

- `x` - Obligatoire int : coordonnées mondiales de la destination X, 0..65535, sur la carte actuelle. Pas les coordonnées de Gump.
- `y` - Obligatoire int : coordonnées mondiales de la destination Y, 0..65535, sur la carte actuelle.
- `z` - Obligatoire int : altitude mondiale cible -128..127. Il s'agit de la hauteur de la surface et non du numéro de l'étage.
- `accuracyXY` - Obligatoire int. Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite des X/Y précis.
- `accuracyZ` - Obligatoire int. Tolérance de hauteur : abs (réel Z - requis Z), limité à 0..255. Zéro nécessite une altitude précise ; 255 désactive pratiquement la limitation de Z.
- `running` — Indicateur booléen obligatoire. true/1 — requête d'exécution, false/0 — étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.
- `timeout` — Limite d'attente facultative en millisecondes ; un argument manquant, 0 et une valeur négative indiquent l'absence de cette limite supplémentaire. Le compte à rebours commence une fois que l'itinéraire est accepté pour exécution ; il ne s'agit pas d'une limite stricte sur la durée de l'appel complet ainsi que sur la préparation de l'itinéraire.
- `maxSteps` — Limite facultative des changements de position observés, pas des paquets réseau. 0/négatif/absent - sans cette limite. Il peut y avoir plusieurs étapes entre les sondages, ce n'est donc pas un compteur de cellules précis.
- `avoidMobiles` — Flag optionnel : true interdit le passage des caractères pris en compte ; false autorise la tentative. Sans argument, moveThroughNPC est utilisé. Le serveur peut toujours refuser l'accès.
- `openDoors` — Drapeau facultatif pour ouvrir les portes en cours de route. Sans argument, moveOpenDoor est utilisé ; true ne donne pas accès aux portes verrouillées.

<a name="uo-movexyz-valeur-de-retour"></a>
### Valeur de retour

int 1 - à la fin du contrôle le personnage est dans la tolérance donnée X/Y/Z, y compris lorsqu'il y était déjà avant le défi. int 0 - coordonnées invalides, échec de lancement, point non atteint ou condition d'arrêt déclenchée. Ce n'est pas le nombre d'étapes ou serial ; En cas d'annulation d'urgence, la procédure est interrompue au lieu de revenir normalement 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-movexyz-comportement"></a>
### Comportement

- Comment ça marche, étape 1 : vérification des coordonnées, de la connexion configurée et des conditions d'endurance. Si le personnage se trouve déjà entre accuracyXY et accuracyZ, renvoie immédiatement 1 sans nouvel itinéraire.
- Étape 2 : construit un itinéraire sur la carte actuelle en tenant compte de la hauteur de la surface, des obstacles et des conditions de passage sélectionnées. Le mode optimisé est activé dans la commande ici ; Il n'est pas nécessaire de transmettre un tel paramètre à MoveXYZ.
- Étape 3 : commence à marcher ou à courir le long du parcours et attend le résultat de la procédure en cours. La ligne après l'appel est exécutée une fois celui-ci terminé ; l'interface client continue de fonctionner.
- Étape 4 : Si une étape échoue ou qu'un nouvel obstacle apparaît, le client peut recalculer l'itinéraire à partir de la position actuelle. Les tentatives sont limitées. Lorsqu'un timeout survient ou que la limite des mouvements observables au-delà de la cible est atteinte, le mouvement s'arrête avec 0.
- Étape 5 : Une fois le mouvement terminé, compare le X/Y/Z réel du client avec la cible. Les deux abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY et abs(Z-z)<=accuracyZ sont requis. Par exemple, pour la cible 1279/540/20 avec des tolérances 1 et 2 X=1278..1280, Y=539..541 conviennent, Z=18..22.
- La forme minimale contient six arguments : UO.MoveXYZ(1279,540,20,1,2,true). Des arguments supplémentaires sont ajoutés à droite dans le délai d'expiration de l'ordre, maxSteps, avoidMobiles, openDoors. Pour spécifier openDoors, les positions précédentes doivent également être réussies ; les espaces vides entre les virgules ne sont pas pris en charge.
- Différence avec NewMoveXY : MoveXYZ prend la hauteur cible comme troisième argument. NewMoveXY a un troisième argument optimisé ; Vous ne pouvez pas y transférer d'altitude. MoveXYZ n'a pas de rappel dans ce runtime.
- L'itinéraire appartient à la procédure qui l'a démarré : son arrêt d'urgence annule le trajet automatique restant. Si un autre parcours ou un autre utilisateur a déjà remplacé l'itinéraire, l'annulation du propriétaire précédent n'affecte pas le nouvel itinéraire. Les étapes déjà envoyées ne sont pas rappelées.
- SetBadLocation et SetBadObject sont utilisés comme instantané des interdictions du runtime actuel lorsque la route est démarrée. Ils sont sauvegardés lors de son recalcul interne. La modification ou l'effacement des listes affecte l'itinéraire suivant, plutôt que d'écraser celui déjà en cours.
- Après avoir accepté la demande, l'appel attend sur le fil de script. La recherche et le recalcul initiaux sont effectués sur le flux de jeu par morceaux : un maximum d'expansion de nœud 32 et un budget souple d'environ 1 ms par morceau. Une vérification complexe de cellule ou une lecture de carte peut dépasser ce budget. Entre les portions, le client continue de mettre à jour ; la limite totale de recherche reste 10000 nœuds.
- le délai d'attente est compté une fois la demande acceptée et inclut les parties ultérieures de recherche et de recalcul. stopOnStuck ne considère pas une recherche en cours comme un caractère bloqué ; Une fois la planification terminée, aucun changement de position n'est à nouveau pris en compte. Le 1/0 final vérifie les coordonnées réelles, pas seulement l'état de préparation du chemin.
- Le résultat prend en compte la position locale du client ; une correction ultérieure du serveur est toujours possible. L'exécution de commandes de mouvement concurrentes à partir de différentes routines modifie l'itinéraire global du personnage.
- Les paramètres moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost et moveBetweenTwoCorners affectent les performances. avoidMobiles/openDoors explicite remplacent les valeurs correspondantes pour cet appel.
- Le résultat 0 n'indique pas la cause exacte. Vérifiez les coordonnées, la connexion, l'endurance et le journal ; ne répétez pas le mouvement à l'infini sans UO.Wait et une limite de tentatives.
- Le pont principal enregistre le numéro de demande, les instances de joueur/Pathfinder/carte et l'index de la carte. Une nouvelle demande, un changement de contexte ou un refus définitif donne 0 ; la vérification est répétée après la lecture des coordonnées et le dernier rappel. Timeout, maxSteps et callback=0 arrêtent uniquement la requête enregistrée, pas une nouvelle route étrangère. Le Bloqué Temporaire, alors que la récupération est toujours active, ne perd pas la possession : l'attente continue. Pour les ponts hérités externes sans IApiMovementOwnershipBridge, le mécanisme compatible précédent est conservé.
- Le Pathfinder général stocke jusqu'à 8 interdictions directionnelles temporaires X/Y/Z pendant 2000 ms, uniquement en cas de mouvement rejeté de la requête active correspondante. La rotation, la séquence inconnue, la resynchronisation et la demande ancienne/étrangère ne créent pas une telle interdiction. Une nouvelle requête externe et la perte du contexte de la carte/du lecteur les effacent. La recherche de géométrie chargée tente de contourner la transition ; il ne s'agit pas de connaître tous les obstacles du serveur. Sans changer les X/Y/Z du lecteur, jusqu'à 8 recalculs internes sont autorisés avec une pause d'au moins 40 ms. Il n'y a pas de parcours complet ou ce budget est épuisé - le parcours se termine. La tâche de coordination se termine ensuite après avoir traité les étapes soumises ; mobile-Follow peut réessayer en raison de son retard.

<a name="uo-movexyz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-movexyz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-cellule-voisine-à-la-même-hauteur---script-direct"></a>
#### 1. Cellule voisine à la même hauteur - script direct

**Paramètres et déroulement de l’exécution :**

- x/y/z est le point cible. accuracyXY=0 et accuracyZ=0 nécessitent une position précise.
- running=false - marcher. Si la surface adjacente a une hauteur différente, le résultat peut être 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-approchez-vous-dun-point-à-la-hauteur-souhaitée-et-vérifiez-le-résultat---fonction-script"></a>
#### 2. Approchez-vous d'un point à la hauteur souhaitée et vérifiez le résultat - fonction script

**Paramètres et déroulement de l’exécution :**

- Préparation : le personnage doit être dans le jeu, et le point doit exister sur la carte actuelle. 1279/540/20 sont des coordonnées d'entraînement : remplacez-les par votre point disponible, incluant la hauteur réelle de la surface.
- 1. destinationX=1279 est le premier argument, la coordonnée mondiale X de la cible.
- 2. destinationY=540 est le deuxième argument, la coordonnée mondiale Y de la cible.
- 3. destinationZ=20 — troisième argument, hauteur. L'équipe doit trouver un passage ou un escalier ; la valeur 20 en elle-même n'est pas transférée au sol.
- 4. accuracyXY=1 vous permet de terminer dans une cellule le long de chaque coordonnée horizontale. La cellule adjacente en diagonale convient également.
- 5. accuracyZ=2 autorise des hauteurs de 18 à 22 inclus. Un match X/Y sur un autre étage ne suffit pas pour réussir.
- 6. running=true requêtes en cours d'exécution. Pour marcher, remplacez true par false.
- 7. timeout=8000 limite l'attente après le début de l'itinéraire à huit secondes. Passé ce temps, alors que le mouvement est encore en cours, la commande l'arrête et renvoie 0.
- 8. maxSteps=100 limite le nombre de changements de position observés. Ce n'est pas le nombre exact de carrés parcourus ; plusieurs étapes peuvent se produire entre les sondages.
- 9. avoidMobiles=true interdit de passer par les caractères pris en compte lors du calcul de l'itinéraire.
- 10. openDoors=true autorise les tentatives d'ouverture de portes en cours de route. Cet indicateur ne contourne pas une porte verrouillée ou les restrictions du serveur.
- atteint reçoit int 1 ou 0 après la fin de l'appel. si atteint == 1 exécute la branche réussie ; sinon, il gère l'échec de l'atteinte de l'objectif sans répéter sans cesse la commande.
- La dernière ligne imprime le X/Y/Z actuel pour vérification. Si la procédure est abandonnée, aucune autre ligne, y compris cette sortie, n'est exécutée.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-courir-avec-des-limites-et-une-interdiction-douvrir-les-portes---classe-de-scénario"></a>
#### 3. Courir avec des limites et une interdiction d'ouvrir les portes - classe de scénario

**Paramètres et déroulement de l’exécution :**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 des mouvements observés, avoidMobiles=true et openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-fonction-prête-à-lemploi-avec-commentaires-à-lintérieur-du-script---script-direct"></a>
#### 4. Fonction prête à l'emploi avec commentaires à l'intérieur du script - script direct

**Paramètres et déroulement de l’exécution :**

- Les lignes avec # sont des commentaires C# : elles sont enregistrées lors de la copie et ne sont pas exécutées. L'exemple contient les deux parties nécessaires : la fonction GoToPoint et la procédure exécutable Main.
- Les six paramètres GoToPoint sont transmis à MoveXYZ sans modification. Quatre paramètres supplémentaires sont spécifiés dans la fonction : 8000 ms, 100 changements de position observés, traversée de caractères et ouverture de porte.
- À cet effet, 1279/540/20 avec des tolérances 1/2 X=1278..1280, Y=539..541, Z=18..22 conviennent. Un point situé à une autre altitude au-delà de 18..22 n'est pas considéré comme atteint.
- Il s'agit d'un wrapper autour de la commande réelle, et non d'une seconde implémentation de la recherche de chemin dans le script. Il n'appelle pas de GetPathArray supplémentaire et ne déclenche pas de tentatives infinies. Si cela n'est pas réalisé, la procédure appelante reçoit 0 et choisit une action supplémentaire.

<a name="uo-movexyz-vitesse-de-conduite-standard"></a>
### Vitesse de conduite standard

Intervalle minimum de pas : marche - marche 400 ms, course 200 ms ; équitation - marche 200 ms, course 100 ms.

Il s'agit de limites client standard et non de paramètres automatiquement définis pour votre partition. La vitesse du serveur et les modes de vol sont comptés séparément. Les minuteries de script peuvent ralentir le mouvement, mais ne réduisent pas ces limites.

Les étapes, les itinéraires, Follow, les commandes souris/touches et la carte utilisent la file d'attente partagée du personnage. Le remplacement de l'itinéraire, le virage ou l'ajustement de la position par le serveur n'annule pas la pause restante après la demande d'étape. Après le délai, il n'y a pas de rafale rapide pour compenser les images perdues. L’attente de confirmation, les obstacles et une mauvaise communication peuvent ralentir le mouvement.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-moverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="uo-moverstop-signatures-c"></a>
### Signatures C#

```csharp
void UO.MoverStop();
```

Arrête l'itinéraire automatique de Pathfinder.

<a name="uo-moverstop-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-moverstop-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="uo-moverstop-comportement"></a>
### Comportement

- Supprime le mouvement automatique local. Les étapes déjà envoyées et les confirmations du serveur ne sont pas rappelées.
- Ce n'est pas TerminateAll : l'exécution des lignes de script restantes et des autres procédures continue.

<a name="uo-moverstop-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moverstop-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="uo-moverstop-1-supprimer-litinéraire---script-direct"></a>
#### 1. Supprimer l'itinéraire - script direct

**Paramètres et déroulement de l’exécution :**

- Il n'y a pas d'arguments.
- La commande ne renvoie pas de code de réussite.

```csharp
UO.MoverStop();
```

<a name="uo-moverstop-2-arrêtez-vous-uniquement-lorsque-la-route-est-active---fonction-de-script"></a>
#### 2. Arrêtez-vous uniquement lorsque la route est active - fonction de script

**Paramètres et déroulement de l’exécution :**

- Move() lit le mouvement automatique.
- Print — message de script local ; ce n'est pas une confirmation du serveur.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moverstop-3-arrêtez-de-bouger-et-vérifiez-la-position---classe-de-script"></a>
#### 3. Arrêtez de bouger et vérifiez la position - classe de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait=100 ms permet au client de traiter les prochains événements.
- Après l'arrêt, les coordonnées sont lues séparément ; le délai ne garantit pas la réception de tous les accusés de réception du réseau.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-moving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="uo-moving-signatures-c"></a>
### Signatures C#

```csharp
int UO.Moving();
```

Vérifie le mouvement de votre personnage.

<a name="uo-moving-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-moving-valeur-de-retour"></a>
### Valeur de retour

int bool (1/0) : 1 - Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de l'atteinte d'un objectif ou du nombre d'étapes.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-moving-comportement"></a>
### Comportement

- Les données locales déjà reçues sont lues. La requête n'ouvre pas le statut et n'oblige pas le serveur à envoyer une mise à jour. Après un décès, une transition de map ou une suppression d'objet, les valeurs peuvent changer entre deux appels.
- Ce sont des fonctions de lecture : affecter le résultat à une variable enregistre l'instantané. Cela ne change pas les caractéristiques du personnage. Les noms ne sont pas sensibles à la casse ; utilisez exactement le formulaire affiché avec le nombre d’arguments requis.

<a name="uo-moving-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-moving-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="uo-moving-1-vérifiez-votre-propre-état---script-direct"></a>
#### 1. Vérifiez votre propre état - script direct

**Paramètres et déroulement de l’exécution :**

- Les parenthèses vides indiquent self. actif — numéro 1 ou 0 ; Le texte du message sert d'exemple de traitement de branchement.
- 1 - Pathfinder automatique est actif ou il y a encore des étapes dans la file d'attente du personnage ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Ce n'est pas une confirmation de l'atteinte d'un objectif ou du nombre d'étapes.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-2-vérifier-la-présence-dun-personnage-est-une-fonction-du-script"></a>
#### 2. Vérifier la présence d'un personnage est une fonction du script

**Paramètres et déroulement de l’exécution :**

- La commande n'a pas d'argument objet : même après Exists(self), elle ne lit que son propre état.
- Exists(self) vérifie la charge du joueur séparément du drapeau demandé. Le monde peut changer entre les contrôles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-3-remarquez-le-changement-détat-sans-attendre-indéfiniment---classe-de-script"></a>
#### 3. Remarquez le changement d'état sans attendre indéfiniment - classe de script

**Paramètres et déroulement de l’exécution :**

- Les deux appels sans arguments se lisent self ; UO.Wait(500) - faites une pause d'une demi-seconde.
- Deux instantanés de drapeau sont comparés. Les transitions entre les prises de vue peuvent être ignorées ; ce n'est pas un abonnement à tous les événements du serveur.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement#uo-newmovexy) · [Русский](RU-UO-Topic-movement#uo-newmovexy) · [English](EN-UO-Topic-movement#uo-newmovexy) · [Deutsch](DE-UO-Topic-movement#uo-newmovexy) · [Français](FR-UO-Topic-movement#uo-newmovexy) · [Italiano](IT-UO-Topic-movement#uo-newmovexy) · [Español](ES-UO-Topic-movement#uo-newmovexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-newmovexy) · [日本語](JA-UO-Topic-movement#uo-newmovexy) · [한국어](KO-UO-Topic-movement#uo-newmovexy)

<a name="uo-newmovexy-signatures-c"></a>
### Signatures C#

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

Déplace le personnage vers X/Y, attend la fin et vérifie l'atteinte de l'objectif ; prend en charge des restrictions et des rappels supplémentaires.

<a name="uo-newmovexy-paramètres"></a>
### Paramètres

- `Xdst` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `x` — Coordonnée mondiale X de la destination, 0..65535. Ce n'est pas serial ou une position à l'intérieur d'un gump.
- `Ydst` — Coordonnée mondiale Y de la destination, 0..65535.
- `y` — Coordonnée mondiale Y de la destination, 0..65535.
- `Optimized` - true - mode normal de recherche et de vérification du chemin à suivre ; false - heuristique réduite et vérification du pas le plus proche. false ne désactive pas l'évitement d'obstacles.
- `Accuracy` — Tolérance pour X et Y dans les cellules : les deux écarts doivent s'y adapter. La valeur est limitée à la plage 0..20 ; 0 nécessite un X/Y précis.
- `Running` - true/1 - requête d'exécution, false/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.
- `timeout` — Limite d'attente facultative en millisecondes ; un argument manquant, 0 et une valeur négative indiquent l'absence de cette limite supplémentaire.
- `maxSteps` — Limite facultative des changements de position observés, pas des paquets réseau. 0/négatif/absent - sans cette limite. Il peut y avoir plusieurs étapes entre les sondages, ce n'est donc pas un compteur de cellules précis.
- `maxDistance` — Limite facultative de la distance initiale max(abs(dx),abs(dy)) jusqu'à la cible. 0/absence le désactive. Il ne s'agit pas de l'écart autorisé lors du parcours ni de la longueur du chemin trouvé.
- `AccuracyZ` — Tolérance de hauteur : abs (Z réel - Z requis), limité par 0..255. Zéro nécessite une altitude précise ; 255 désactive essentiellement la limite Z. Pour NewMoveXY, le Z cible est égal au Z du personnage lorsqu'il est invoqué ; la tolérance par défaut est 255.
- `avoidMobiles` — Flag optionnel : true interdit le passage des caractères pris en compte ; false autorise la tentative. Sans argument, moveThroughNPC est utilisé. Le serveur peut toujours refuser l'accès.
- `openDoors` — Drapeau facultatif pour ouvrir les portes en cours de route. Sans argument, moveOpenDoor est utilisé ; true ne donne pas accès aux portes verrouillées.
- `stopOnStuck` - true termine le mouvement avec 0, si après planification environ 1000 ms X/Y/Z n'ont pas changé. Les parties actives de recherche et de recalcul réinitialisent ce temporisateur ; le délai d'attente séparé continue de fonctionner. La valeur par défaut est false.

<a name="uo-newmovexy-valeur-de-retour"></a>
### Valeur de retour

int 1 - à la fin du contrôle le personnage est dans la tolérance donnée X/Y/Z, y compris lorsqu'il y était déjà avant le défi. int 0 - coordonnées invalides, échec de lancement, point non atteint ou condition d'arrêt déclenchée. Ce n'est pas le nombre d'étapes ou serial ; En cas d'annulation d'urgence, la procédure est interrompue au lieu de revenir normalement 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-newmovexy-comportement"></a>
### Comportement

- La route A* complète est construite avant la première étape, par courtes portions entre les mises à jour du client. Lorsque Optimized=true les cellules 4 suivantes du chemin sont vérifiées ; lorsque false est le pas le plus proche. Il s'agit d'une vérification du chemin déjà calculé, et non de la distance de l'ensemble de l'itinéraire ni des curseurs de détour lors du déplacement de la souris.
- Une panne du serveur DenyWalk ou un nouvel obstacle demande un recalcul à partir de la position actuelle après avoir terminé la file d'attente des étapes. Le nombre de répétitions et la fréquence des recalculs sont limités ; aucun chemin ne peut terminer le mouvement par 0.
- L'itinéraire appartient à la procédure qui l'a démarré : son arrêt d'urgence annule le trajet automatique restant. Si un autre parcours ou un autre utilisateur a déjà remplacé l'itinéraire, l'annulation du propriétaire précédent n'affecte pas le nouvel itinéraire. Les étapes déjà envoyées ne sont pas rappelées.
- SetBadLocation et SetBadObject sont utilisés comme instantané des interdictions du runtime actuel lorsque la route est démarrée. Ils sont sauvegardés lors de son recalcul interne. La modification ou l'effacement des listes affecte l'itinéraire suivant, plutôt que d'écraser celui déjà en cours.
- Après avoir accepté la demande, l'appel attend sur le fil de script. La recherche et le recalcul initiaux sont effectués sur le flux de jeu par morceaux : un maximum d'expansion de nœud 32 et un budget souple d'environ 1 ms par morceau. Une vérification complexe de cellule ou une lecture de carte peut dépasser ce budget. Entre les portions, le client continue de mettre à jour ; la limite totale de recherche reste 10000 nœuds.
- le délai d'attente est compté une fois la demande acceptée et inclut les parties ultérieures de recherche et de recalcul. stopOnStuck ne considère pas une recherche en cours comme un caractère bloqué ; Une fois la planification terminée, aucun changement de position n'est à nouveau pris en compte. Le 1/0 final vérifie les coordonnées réelles, pas seulement l'état de préparation du chemin.
- Le résultat prend en compte la position locale du client ; une correction ultérieure du serveur est toujours possible. L'exécution de commandes de mouvement concurrentes à partir de différentes routines modifie l'itinéraire global du personnage.
- Les paramètres moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost et moveBetweenTwoCorners affectent les performances. avoidMobiles/openDoors explicite remplacent les valeurs correspondantes pour cet appel.
- Le résultat 0 n'indique pas la cause exacte. Vérifiez les coordonnées, la connexion, l'endurance et le journal ; ne répétez pas le mouvement à l'infini sans UO.Wait et une limite de tentatives.
- Le pont principal enregistre le numéro de demande, les instances de joueur/Pathfinder/carte et l'index de la carte. Une nouvelle demande, un changement de contexte ou un refus définitif donne 0 ; la vérification est répétée après la lecture des coordonnées et le dernier rappel. Timeout, maxSteps et callback=0 arrêtent uniquement la requête enregistrée, pas une nouvelle route étrangère. Le Bloqué Temporaire, alors que la récupération est toujours active, ne perd pas la possession : l'attente continue. Pour les ponts hérités externes sans IApiMovementOwnershipBridge, le mécanisme compatible précédent est conservé.
- Le Pathfinder général stocke jusqu'à 8 interdictions directionnelles temporaires X/Y/Z pendant 2000 ms, uniquement en cas de mouvement rejeté de la requête active correspondante. La rotation, la séquence inconnue, la resynchronisation et la demande ancienne/étrangère ne créent pas une telle interdiction. Une nouvelle requête externe et la perte du contexte de la carte/du lecteur les effacent. La recherche de géométrie chargée tente de contourner la transition ; il ne s'agit pas de connaître tous les obstacles du serveur. Sans changer les X/Y/Z du lecteur, jusqu'à 8 recalculs internes sont autorisés avec une pause d'au moins 40 ms. Il n'y a pas de parcours complet ou ce budget est épuisé - le parcours se termine. La tâche de coordination se termine ensuite après avoir traité les étapes soumises ; mobile-Follow peut réessayer en raison de son retard.

Le rappel d'étape dans C# est explicitement enregistré via RegisterStepCallback(name, Func<int,int,int,bool>) ou Func<int,int,int,int>. Les coordonnées x/y/z sont transmises sous la forme int ; false/0 arrête l'itinéraire, true/nombre non nul continue. L'enregistrement est valable dans l'exécution en cours et est libéré avec celle-ci.

<a name="uo-newmovexy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-newmovexy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-atteignez-le-point-suivant-et-vérifiez-le-résultat---script-direct"></a>
#### 1. Atteignez le point suivant et vérifiez le résultat - script direct

**Paramètres et déroulement de l’exécution :**

- x/y — objectif mondial ; Optimized=true, Accuracy=0 nécessite un X/Y précis, Running=false spécifie la marche.
- ok - int 1 ou 0, pas le nombre de cellules passées. La cible doit être disponible sur la carte actuelle.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-newmovexy-2-courir-avec-une-limite-de-temps-et-de-distance---fonction-de-script"></a>
#### 2. Courir avec une limite de temps et de distance - Fonction de script

**Paramètres et déroulement de l’exécution :**

- 1445/1690 - exemple d'objectif ; Accuracy=1 permet de se garer à proximité. En cours d'exécution=true. StepCallback=0 désactive le rappel.
- délai d'attente=5000 ms ; maxSteps=100 mouvements observés ; maxDistance=30 est vérifié depuis l'origine.
- AccuracyZ=255 ne nécessite pas de sol ; avoidMobiles=true, openDoors=true, stopOnStuck=true incluent ces conditions.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-test-dendurance-en-rappel---classe-de-script"></a>
#### 3. Test d'endurance en rappel - classe de script

**Paramètres et déroulement de l’exécution :**

- StepCallback="AfterStep" reçoit trois coordonnées. L'inscription RegisterStepCallback associe le nom au délégué bool. Lorsque Stamina <= 10 il renvoie false et s'arrête de bouger ; true continue le parcours.
- timeout=5000 ms limite l'attente. Le rappel est appelé après qu'un changement est remarqué et n'est pas garanti pour chaque étape du réseau ; Ne faites pas une longue attente ou un nouvel itinéraire.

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

<a name="uo-newmovexy-4-gotopoint--code-de-fonction-dassistance-complet-et-main---script-direct"></a>
#### 4. GoToPoint : code de fonction d'assistance complet et Main - script direct

**Paramètres et déroulement de l’exécution :**

- GoToPoint est une fonction d'assistance pour cet exemple uniquement. Ses quatre paramètres x/y/précision/exécution sont décrits au-dessus de la déclaration de la fonction ; le corps complet de la fonction se trouve dans le même bloc copié.
- Main évalue la cible et appelle GoToPoint. Il ajoute optimisé=true, callback=0, timeout=8000 et maxSteps=100, appelle NewMoveXY une fois et renvoie le int renvoyé à Main.
- NewMoveXY est une commande client intégrée. Sa recherche A*, son contrôle de perméabilité et le traitement des étapes du serveur sont implémentés dans le client, et non dans des procédures cachées supplémentaires de ce script.
- Dans cet exemple, le rappel est désactivé. Si un autre exemple spécifie un nom de rappel ou appelle une fonction de script supplémentaire, sa définition doit également être donnée dans son intégralité.
- Dans C# vérifiez si (atteint != 0); un résultat numérique de 0 indique un échec. Une comparaison directe de int avec bool n'est pas acceptable. Une annulation d'urgence interrompt l'exécution et n'est pas nécessaire pour renvoyer false.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement#uo-opendoor) · [Русский](RU-UO-Topic-movement#uo-opendoor) · [English](EN-UO-Topic-movement#uo-opendoor) · [Deutsch](DE-UO-Topic-movement#uo-opendoor) · [Français](FR-UO-Topic-movement#uo-opendoor) · [Italiano](IT-UO-Topic-movement#uo-opendoor) · [Español](ES-UO-Topic-movement#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-opendoor) · [日本語](JA-UO-Topic-movement#uo-opendoor) · [한국어](KO-UO-Topic-movement#uo-opendoor)

<a name="uo-opendoor-signatures-c"></a>
### Signatures C#

```csharp
void UO.OpenDoor();
```

Demande que la porte soit ouverte pour le personnage.

<a name="uo-opendoor-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-opendoor-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

<a name="uo-opendoor-comportement"></a>
### Comportement

- OpenDoor appelle GameActions.OpenDoor via Invoke. La porte série n'est pas acceptée ; les règles de recherche et de découverte appartiennent à GameActions/server.
- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

<a name="uo-opendoor-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-opendoor-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-appel-direct---script-direct"></a>
#### 1. Appel direct - script direct

**Paramètres et déroulement de l’exécution :**

- Demande que la porte soit ouverte pour le personnage.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-option-explicite---fonction-de-script"></a>
#### 2. Option explicite - fonction de script

**Paramètres et déroulement de l’exécution :**

- OpenDoor appelle GameActions.OpenDoor via Invoke. La porte série n'est pas acceptée ; les règles de recherche et de découverte appartiennent à GameActions/server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-fonction-dassistance-complète---classe-de-script"></a>
#### 3. Fonction d'assistance complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- Dans les exemples, UO.Wait spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

---

<a name="uo-pmove"></a>
## UO.PMove

[Українська](UO-Topic-movement#uo-pmove) · [Русский](RU-UO-Topic-movement#uo-pmove) · [English](EN-UO-Topic-movement#uo-pmove) · [Deutsch](DE-UO-Topic-movement#uo-pmove) · [Français](FR-UO-Topic-movement#uo-pmove) · [Italiano](IT-UO-Topic-movement#uo-pmove) · [Español](ES-UO-Topic-movement#uo-pmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-pmove) · [日本語](JA-UO-Topic-movement#uo-pmove) · [한국어](KO-UO-Topic-movement#uo-pmove)

<a name="uo-pmove-signatures-c"></a>
### Signatures C#

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

Commande de déplacement compatible vers X/Y via des étapes clés distinctes avec une limite de 30 secondes.

<a name="uo-pmove-paramètres"></a>
### Paramètres

- `targetX` — Ciblez le monde X.
- `x` — Ciblez le monde X.
- `targetY` — Ciblez le monde Y.
- `y` — Ciblez le monde Y.
- `z` — Le troisième argument compatible est accepté mais ignoré. Pour contrôler la hauteur, utilisez MoveXYZ.

<a name="uo-pmove-valeur-de-retour"></a>
### Valeur de retour

void - aucune valeur de retour. Appelez sur une ligne séparée ; ce n'est pas true/false ou le nombre d'étapes.

<a name="uo-pmove-comportement"></a>
### Comportement

- Il s'agit d'un simple mouvement vers la cible avec une pause 75 ms entre les tentatives, sans recherche complète de détour. Pour les nouveaux scénarios avec obstacles, utilisez NewMoveXY.
- Si les valeurs exactes X/Y ne sont pas atteintes dans les 30 secondes, un message s'affiche. Vous ne pouvez pas obtenir de succès à partir du résultat void ; comparer les coordonnées.
- MoveOff désactive les étapes clés de cette commande, MoveOn la réactive. PMove avec le mouvement désactivé peut toujours attendre jusqu'à la limite.

<a name="uo-pmove-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-pmove-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

La commande forme une instruction séparée. Le message précédent indique le début de l’appel et ne confirme aucune action du serveur.

```csharp
UO.Print("Calling UO.PMove");
UO.PMove((UO.GetX() + 1), UO.GetY());
```

<a name="uo-pmove-1-passez-la-cellule-suivante---script-direct"></a>
#### 1. Passez la cellule suivante - script direct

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

<a name="uo-pmove-2-vérifier-le-résultat-par-coordonnées---fonction-de-script"></a>
#### 2. Vérifier le résultat par coordonnées - fonction de script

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

<a name="uo-pmove-3-le-formulaire-compatible-avec-le-troisième-argument-est-la-classe-de-script"></a>
#### 3. Le formulaire compatible avec le troisième argument est la classe de script

**Paramètres et déroulement de l’exécution :**

- X/Y correspond à ceux actuels, il n'est donc pas nécessaire d'y aller.
- z=20 est ignoré et ne monte pas au dernier étage. Pour cela, vous avez besoin de MoveXYZ avec un véritable point d'escalier.

<a name="uo-pmove-vitesse-de-conduite-standard"></a>
### Vitesse de conduite standard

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

---

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement#uo-predicteddirection) · [Русский](RU-UO-Topic-movement#uo-predicteddirection) · [English](EN-UO-Topic-movement#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement#uo-predicteddirection) · [Français](FR-UO-Topic-movement#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement#uo-predicteddirection) · [Español](ES-UO-Topic-movement#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predicteddirection) · [日本語](JA-UO-Topic-movement#uo-predicteddirection) · [한국어](KO-UO-Topic-movement#uo-predicteddirection)

<a name="uo-predicteddirection-signatures-c"></a>
### Signatures C#

```csharp
int UO.PredictedDirection();
```

Lit le côté de la direction prédite après les pas déjà mis en file d'attente du personnage.

<a name="uo-predicteddirection-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-predicteddirection-valeur-de-retour"></a>
### Valeur de retour

int direction 0..7, sans bit d'exécution. 0 - nord ou absence de caractère.

<a name="uo-predicteddirection-comportement"></a>
### Comportement

- Seule la fonction affichée dans la syntaxe est UO sans arguments. Il n'y a pas de paramètres de cible, serial, type, de cible, de distance ou de délai d'attente. Le nombre non bool, ID ou la notation de tuile : 1 ne signifie pas atteindre l'objectif.
- GetEndPosition lit la direction X/Y/Z/du dernier Mobile.Step déjà ajouté. Lorsque la file d'attente est vide, lit la position/direction actuelle du personnage. Il s'agit d'une lecture O(1) : l'étape n'est pas récupérée, le mouvement et le paquet ne sont pas envoyés, la route n'est pas calculée, la commande n'attend pas de réalisation.
- Directions du monde : 0 nord, 1 nord-est, 2 est, 3 sud-est, 4 sud, 5 sud-ouest, 6 ouest, 7 nord-ouest. L'écran est isométrique. Direction.Mask supprime l'indicateur en cours d'exécution ; la vitesse ne revient pas.
- Il s'agit d'une prévision locale, pas d'une arrivée confirmée. Des étapes nouvelles/terminées, une panne de serveur, la suppression de la file d'attente ou la téléportation peuvent le modifier. Les appels de composants individuels ne sont pas atomiques ; une correspondance X ne prouve pas une correspondance Y/Z ou une confirmation du serveur.
- Invoke effectue une lecture sur le thread du jeu ; Le thread de travail attend que le gestionnaire traite la demande. L'annulation du script interrompt l'attente. Les pauses et les demandes réseau supplémentaires ne sont pas ajoutées.
- Les implémentations externes d'IApiBridge sans IPredictedMovementBridge conservent une lecture de secours des coordonnées/direction actuelles. Le classique UO implémente une interface sensible aux files d'attente.

<a name="uo-predicteddirection-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-predicteddirection-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-lire-un-composant---script-direct"></a>
#### 1. Lire un composant - script direct

**Paramètres et déroulement de l’exécution :**

- prédit enregistre un appel sans arguments ; Convert.ToString formate le numéro du journal.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-observer-le-changement-des-prévisions---fonction-de-script"></a>
#### 2. Observer le changement des prévisions - fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(100) met l'exemple en pause pendant 100 ms. avant et après peuvent coïncider même avec un mouvement intermédiaire ; ces lectures ne déclenchent pas de mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-fonction-de-comparaison-complète---classe-de-script"></a>
#### 3. Fonction de comparaison complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- attendu - un exemple de coordonnées/hauteur/direction, pas un argument de la commande native. PredictionEquals vérifie UO.Self(), lit la valeur une fois et renvoie 1 (condition remplie) si elle est égale, sinon 0 (condition non remplie). L’intégralité du code de fonction est affiché sous Principal. La coïncidence d'un composant ne signifie pas l'arrivée.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement#uo-predictedx) · [Русский](RU-UO-Topic-movement#uo-predictedx) · [English](EN-UO-Topic-movement#uo-predictedx) · [Deutsch](DE-UO-Topic-movement#uo-predictedx) · [Français](FR-UO-Topic-movement#uo-predictedx) · [Italiano](IT-UO-Topic-movement#uo-predictedx) · [Español](ES-UO-Topic-movement#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedx) · [日本語](JA-UO-Topic-movement#uo-predictedx) · [한국어](KO-UO-Topic-movement#uo-predictedx)

<a name="uo-predictedx-signatures-c"></a>
### Signatures C#

```csharp
int UO.PredictedX();
```

Lit la coordonnée X prédite après les pas déjà mis en file d'attente du personnage.

<a name="uo-predictedx-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-predictedx-valeur-de-retour"></a>
### Valeur de retour

int X dans les cellules de la carte. 0 - coordonnée valide ou absence de caractère.

<a name="uo-predictedx-comportement"></a>
### Comportement

- Seule la fonction affichée dans la syntaxe est UO sans arguments. Il n'y a pas de paramètres de cible, serial, type, de cible, de distance ou de délai d'attente. Le nombre non bool, ID ou la notation de tuile : 1 ne signifie pas atteindre l'objectif.
- GetEndPosition lit la direction X/Y/Z/du dernier Mobile.Step déjà ajouté. Lorsque la file d'attente est vide, lit la position/direction actuelle du personnage. Il s'agit d'une lecture O(1) : l'étape n'est pas récupérée, le mouvement et le paquet ne sont pas envoyés, la route n'est pas calculée, la commande n'attend pas de réalisation.
- X et Y sont des coordonnées du monde/carte, pas des pixels de conteneur. Z est la hauteur, pas le numéro d'étage. Un seul composant est renvoyé, pas un tableau ni la destination finale de l'ensemble de l'itinéraire.
- Il s'agit d'une prévision locale, pas d'une arrivée confirmée. Des étapes nouvelles/terminées, une panne de serveur, la suppression de la file d'attente ou la téléportation peuvent le modifier. Les appels de composants individuels ne sont pas atomiques ; une correspondance X ne prouve pas une correspondance Y/Z ou une confirmation du serveur.
- Invoke effectue une lecture sur le thread du jeu ; Le thread de travail attend que le gestionnaire traite la demande. L'annulation du script interrompt l'attente. Les pauses et les demandes réseau supplémentaires ne sont pas ajoutées.
- Les implémentations externes d'IApiBridge sans IPredictedMovementBridge conservent une lecture de secours des coordonnées/direction actuelles. Le classique UO implémente une interface sensible aux files d'attente.

<a name="uo-predictedx-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-predictedx-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-lire-un-composant---script-direct"></a>
#### 1. Lire un composant - script direct

**Paramètres et déroulement de l’exécution :**

- prédit enregistre un appel sans arguments ; Convert.ToString formate le numéro du journal.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-observer-le-changement-des-prévisions---fonction-de-script"></a>
#### 2. Observer le changement des prévisions - fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(100) met l'exemple en pause pendant 100 ms. avant et après peuvent coïncider même avec un mouvement intermédiaire ; ces lectures ne déclenchent pas de mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3-fonction-de-comparaison-complète---classe-de-script"></a>
#### 3. Fonction de comparaison complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- attendu - un exemple de coordonnées/hauteur/direction, pas un argument de la commande native. PredictionEquals vérifie UO.Self(), lit la valeur une fois et renvoie 1 (condition remplie) si elle est égale, sinon 0 (condition non remplie). L’intégralité du code de fonction est affiché sous Principal. La coïncidence d'un composant ne signifie pas l'arrivée.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement#uo-predictedy) · [Русский](RU-UO-Topic-movement#uo-predictedy) · [English](EN-UO-Topic-movement#uo-predictedy) · [Deutsch](DE-UO-Topic-movement#uo-predictedy) · [Français](FR-UO-Topic-movement#uo-predictedy) · [Italiano](IT-UO-Topic-movement#uo-predictedy) · [Español](ES-UO-Topic-movement#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedy) · [日本語](JA-UO-Topic-movement#uo-predictedy) · [한국어](KO-UO-Topic-movement#uo-predictedy)

<a name="uo-predictedy-signatures-c"></a>
### Signatures C#

```csharp
int UO.PredictedY();
```

Lit la coordonnée Y prédite après les pas déjà mis en file d'attente du personnage.

<a name="uo-predictedy-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-predictedy-valeur-de-retour"></a>
### Valeur de retour

int Y dans les cellules de la carte. 0 - coordonnée valide ou absence de caractère.

<a name="uo-predictedy-comportement"></a>
### Comportement

- Seule la fonction affichée dans la syntaxe est UO sans arguments. Il n'y a pas de paramètres de cible, serial, type, de cible, de distance ou de délai d'attente. Le nombre non bool, ID ou la notation de tuile : 1 ne signifie pas atteindre l'objectif.
- GetEndPosition lit la direction X/Y/Z/du dernier Mobile.Step déjà ajouté. Lorsque la file d'attente est vide, lit la position/direction actuelle du personnage. Il s'agit d'une lecture O(1) : l'étape n'est pas récupérée, le mouvement et le paquet ne sont pas envoyés, la route n'est pas calculée, la commande n'attend pas de réalisation.
- X et Y sont des coordonnées du monde/carte, pas des pixels de conteneur. Z est la hauteur, pas le numéro d'étage. Un seul composant est renvoyé, pas un tableau ni la destination finale de l'ensemble de l'itinéraire.
- Il s'agit d'une prévision locale, pas d'une arrivée confirmée. Des étapes nouvelles/terminées, une panne de serveur, la suppression de la file d'attente ou la téléportation peuvent le modifier. Les appels de composants individuels ne sont pas atomiques ; une correspondance X ne prouve pas une correspondance Y/Z ou une confirmation du serveur.
- Invoke effectue une lecture sur le thread du jeu ; Le thread de travail attend que le gestionnaire traite la demande. L'annulation du script interrompt l'attente. Les pauses et les demandes réseau supplémentaires ne sont pas ajoutées.
- Les implémentations externes d'IApiBridge sans IPredictedMovementBridge conservent une lecture de secours des coordonnées/direction actuelles. Le classique UO implémente une interface sensible aux files d'attente.

<a name="uo-predictedy-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-predictedy-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-lire-un-composant---script-direct"></a>
#### 1. Lire un composant - script direct

**Paramètres et déroulement de l’exécution :**

- prédit enregistre un appel sans arguments ; Convert.ToString formate le numéro du journal.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-observer-le-changement-des-prévisions---fonction-de-script"></a>
#### 2. Observer le changement des prévisions - fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(100) met l'exemple en pause pendant 100 ms. avant et après peuvent coïncider même avec un mouvement intermédiaire ; ces lectures ne déclenchent pas de mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3-fonction-de-comparaison-complète---classe-de-script"></a>
#### 3. Fonction de comparaison complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- attendu - un exemple de coordonnées/hauteur/direction, pas un argument de la commande native. PredictionEquals vérifie UO.Self(), lit la valeur une fois et renvoie 1 (condition remplie) si elle est égale, sinon 0 (condition non remplie). L’intégralité du code de fonction est affiché sous Principal. La coïncidence d'un composant ne signifie pas l'arrivée.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement#uo-predictedz) · [Русский](RU-UO-Topic-movement#uo-predictedz) · [English](EN-UO-Topic-movement#uo-predictedz) · [Deutsch](DE-UO-Topic-movement#uo-predictedz) · [Français](FR-UO-Topic-movement#uo-predictedz) · [Italiano](IT-UO-Topic-movement#uo-predictedz) · [Español](ES-UO-Topic-movement#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedz) · [日本語](JA-UO-Topic-movement#uo-predictedz) · [한국어](KO-UO-Topic-movement#uo-predictedz)

<a name="uo-predictedz-signatures-c"></a>
### Signatures C#

```csharp
int UO.PredictedZ();
```

Lit la hauteur Z prévue après les pas déjà mis en file d'attente du personnage.

<a name="uo-predictedz-paramètres"></a>
### Paramètres

Il n'y a pas de paramètres.

<a name="uo-predictedz-valeur-de-retour"></a>
### Valeur de retour

int Z, hauteur signée -128..127; une valeur négative est retenue. 0 - hauteur acceptable ou absence du personnage.

<a name="uo-predictedz-comportement"></a>
### Comportement

- Seule la fonction affichée dans la syntaxe est UO sans arguments. Il n'y a pas de paramètres de cible, serial, type, de cible, de distance ou de délai d'attente. Le nombre non bool, ID ou la notation de tuile : 1 ne signifie pas atteindre l'objectif.
- GetEndPosition lit la direction X/Y/Z/du dernier Mobile.Step déjà ajouté. Lorsque la file d'attente est vide, lit la position/direction actuelle du personnage. Il s'agit d'une lecture O(1) : l'étape n'est pas récupérée, le mouvement et le paquet ne sont pas envoyés, la route n'est pas calculée, la commande n'attend pas de réalisation.
- X et Y sont des coordonnées du monde/carte, pas des pixels de conteneur. Z est la hauteur, pas le numéro d'étage. Un seul composant est renvoyé, pas un tableau ni la destination finale de l'ensemble de l'itinéraire.
- Il s'agit d'une prévision locale, pas d'une arrivée confirmée. Des étapes nouvelles/terminées, une panne de serveur, la suppression de la file d'attente ou la téléportation peuvent le modifier. Les appels de composants individuels ne sont pas atomiques ; une correspondance X ne prouve pas une correspondance Y/Z ou une confirmation du serveur.
- Invoke effectue une lecture sur le thread du jeu ; Le thread de travail attend que le gestionnaire traite la demande. L'annulation du script interrompt l'attente. Les pauses et les demandes réseau supplémentaires ne sont pas ajoutées.
- Les implémentations externes d'IApiBridge sans IPredictedMovementBridge conservent une lecture de secours des coordonnées/direction actuelles. Le classique UO implémente une interface sensible aux files d'attente.

<a name="uo-predictedz-scripts-c-autonomes"></a>
### Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-predictedz-exemple-simple"></a>
#### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-lire-un-composant---script-direct"></a>
#### 1. Lire un composant - script direct

**Paramètres et déroulement de l’exécution :**

- prédit enregistre un appel sans arguments ; Convert.ToString formate le numéro du journal.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-observer-le-changement-des-prévisions---fonction-de-script"></a>
#### 2. Observer le changement des prévisions - fonction de script

**Paramètres et déroulement de l’exécution :**

- UO.Wait(100) met l'exemple en pause pendant 100 ms. avant et après peuvent coïncider même avec un mouvement intermédiaire ; ces lectures ne déclenchent pas de mouvement.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedz-3-fonction-de-comparaison-complète---classe-de-script"></a>
#### 3. Fonction de comparaison complète - Classe de script

**Paramètres et déroulement de l’exécution :**

- attendu - un exemple de coordonnées/hauteur/direction, pas un argument de la commande native. PredictionEquals vérifie UO.Self(), lit la valeur une fois et renvoie 1 (condition remplie) si elle est égale, sinon 0 (condition non remplie). L’intégralité du code de fonction est affiché sous Principal. La coïncidence d'un composant ne signifie pas l'arrivée.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
