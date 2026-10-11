[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Mouvement

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Mouvement des personnages, construction de chemins, portes, obstacles et retards de pas. Les commandes pour déplacer des objets se trouvent dans Articles → Moving Articles.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Follow | [UO.Follow](FR-API-UO-Follow) - suivi d'arrière-plan, distance et arrêt. |
| Move | [UO.Move](FR-API-UO-Move) |
| MoveXY | [UO.MoveXY](FR-API-UO-MoveXY) |
| MoveXYZ | [UO.MoveXYZ](FR-API-UO-MoveXYZ) |
| NewMoveXY | [UO.NewMoveXY](FR-API-UO-NewMoveXY) |
| Step | [UO.Step](FR-API-UO-Step) |
| StepQ | [UO.StepQ](FR-API-UO-StepQ) |
| PMove | [UO.PMove](FR-API-UO-PMove) |
| Direction | [UO.Direction](FR-API-UO-Direction) |
| CalcDir | [UO.CalcDir](FR-API-UO-CalcDir) |
| AlwaysRun | [UO.AlwaysRun](FR-API-UO-AlwaysRun) |
| Exploration | [UO.GetPathArray](FR-API-UO-GetPathArray) · [UO.GetPathArray3D](FR-API-UO-GetPathArray3D) · [UO.NewMoveXY](FR-API-UO-NewMoveXY) |
| GetPathArray | [UO.GetPathArray](FR-API-UO-GetPathArray) |
| GetPathArray3D | [UO.GetPathArray3D](FR-API-UO-GetPathArray3D) |
| ClientPath | [UO.ClientPath](FR-API-UO-ClientPath) - chemin d'accès au dossier client, pas à l'itinéraire du jeu ; voir Profils et configuration. |
| Doors | [UO.OpenDoor](FR-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](FR-API-UO-LastStepQUsedDoor) · [UO.moveOpenDoor](FR-API-UO-moveOpenDoor) |
| Obstacles | [UO.IsWorldCellPassable](FR-API-UO-IsWorldCellPassable) · [UO.SetBadLocation](FR-API-UO-SetBadLocation) · [UO.moveThroughNPC](FR-API-UO-moveThroughNPC) · [UO.moveThroughCorner](FR-API-UO-moveThroughCorner) |
| Paramètres de mouvement | [UO.moveCheckStamina](FR-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](FR-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](FR-API-UO-moveHeuristicMult) · [UO.moveTurnCost](FR-API-UO-moveTurnCost) · [UO.moveBetweenTwoCorners](FR-API-UO-moveBetweenTwoCorners) |
| Predicted X / Y / Z | [UO.PredictedX](FR-API-UO-PredictedX) · [UO.PredictedY](FR-API-UO-PredictedY) · [UO.PredictedZ](FR-API-UO-PredictedZ) |
| Minuteries de mouvement | [UO.GetRunMountTimer](FR-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](FR-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](FR-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](FR-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](FR-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](FR-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](FR-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](FR-API-UO-SetWalkUnmountTimer) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Mouvement

[UO.Move](FR-API-UO-Move) · [UO.MoveXY](FR-API-UO-MoveXY) · [UO.MoveXYZ](FR-API-UO-MoveXYZ) · [UO.NewMoveXY](FR-API-UO-NewMoveXY) · [UO.Step](FR-API-UO-Step) · [UO.StepQ](FR-API-UO-StepQ) · [UO.PMove](FR-API-UO-PMove) · [UO.MoveOn](FR-API-UO-MoveOn) · [UO.MoveOff](FR-API-UO-MoveOff) · [UO.MoverStop](FR-API-UO-MoverStop) · [UO.CancelMove](FR-API-UO-CancelMove) · [UO.Moving](FR-API-UO-Moving) · [UO.IsMoving](FR-API-UO-IsMoving) · [UO.GetRun](FR-API-UO-GetRun) · [UO.IsRunning](FR-API-UO-IsRunning) · [UO.AlwaysRun](FR-API-UO-AlwaysRun) · [UO.FixWalk](FR-API-UO-FixWalk)

### Direction

[UO.Dir](FR-API-UO-Dir) · [UO.Direction](FR-API-UO-Direction) · [UO.GetDir](FR-API-UO-GetDir) · [UO.GetDirection](FR-API-UO-GetDirection) · [UO.CalcDir](FR-API-UO-CalcDir) · [UO.PredictedDirection](FR-API-UO-PredictedDirection)

### Orientation

[UO.GetPathArray](FR-API-UO-GetPathArray) · [UO.GetPathArray3D](FR-API-UO-GetPathArray3D) · [UO.AddStep](FR-API-UO-AddStep) · [UO.AddDir](FR-API-UO-AddDir)

### Portes

[UO.OpenDoor](FR-API-UO-OpenDoor) · [UO.LastStepQUsedDoor](FR-API-UO-LastStepQUsedDoor)

### Paramètres de mouvement

[UO.moveBetweenTwoCorners](FR-API-UO-moveBetweenTwoCorners) · [UO.moveCheckStamina](FR-API-UO-moveCheckStamina) · [UO.moveExitOnDisconnect](FR-API-UO-moveExitOnDisconnect) · [UO.moveHeuristicMult](FR-API-UO-moveHeuristicMult) · [UO.moveOpenDoor](FR-API-UO-moveOpenDoor) · [UO.moveThroughCorner](FR-API-UO-moveThroughCorner) · [UO.moveThroughNPC](FR-API-UO-moveThroughNPC) · [UO.moveTurnCost](FR-API-UO-moveTurnCost)

### Prédit X / Y / Z

[UO.PredictedX](FR-API-UO-PredictedX) · [UO.PredictedY](FR-API-UO-PredictedY) · [UO.PredictedZ](FR-API-UO-PredictedZ)

### Minuteries de mouvement

[UO.GetRunMountTimer](FR-API-UO-GetRunMountTimer) · [UO.GetRunUnMountTimer](FR-API-UO-GetRunUnMountTimer) · [UO.GetWalkMountTimer](FR-API-UO-GetWalkMountTimer) · [UO.GetWalkUnmountTimer](FR-API-UO-GetWalkUnmountTimer) · [UO.SetRunMountTimer](FR-API-UO-SetRunMountTimer) · [UO.SetRunUnmountTimer](FR-API-UO-SetRunUnmountTimer) · [UO.SetWalkMountTimer](FR-API-UO-SetWalkMountTimer) · [UO.SetWalkUnmountTimer](FR-API-UO-SetWalkUnmountTimer)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.NewMoveXY

[Paramètres, résultat et tous les scénarios](FR-API-UO-NewMoveXY)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetPathArray3D)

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
