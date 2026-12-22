# UO.MoveXYZ

[Fonctions internes et code source](FR-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-signatures-c"></a>
## Signatures C#

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Déplace le personnage vers un point du monde avec des tolérances horizontales et verticales distinctes.

<a name="uo-movexyz-paramètres"></a>
## Paramètres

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
## Valeur de retour

int 1 - à la fin du contrôle le personnage est dans la tolérance donnée X/Y/Z, y compris lorsqu'il y était déjà avant le défi. int 0 - coordonnées invalides, échec de lancement, point non atteint ou condition d'arrêt déclenchée. Ce n'est pas le nombre d'étapes ou serial ; En cas d'annulation d'urgence, la procédure est interrompue au lieu de revenir normalement 0.

Le résultat de la commande est un indicateur numérique : 1 signifie une condition remplie, 0 signifie une condition non remplie. Après var result = command(...) vérifiez si (result != 0) ou if (result == 0). Enregistrez le résultat d'un appel : un appel répété peut effectuer à nouveau l'action ou lire l'état qui a déjà changé.

<a name="uo-movexyz-comportement"></a>
## Comportement

- Comment ça marche, étape 1 : vérification des coordonnées, de la connexion configurée et des conditions d'endurance. Si le personnage se trouve déjà entre accuracyXY et accuracyZ, renvoie immédiatement 1 sans nouvel itinéraire.
- Étape 2 : construit un itinéraire sur la carte actuelle en tenant compte de la hauteur de la surface, des obstacles et des conditions de passage sélectionnées. Le mode optimisé est activé dans la commande ici ; Il n'est pas nécessaire de transmettre un tel paramètre à MoveXYZ.
- Étape 3 : commence à marcher ou à courir le long du parcours et attend le résultat de la procédure en cours. La ligne après l'appel est exécutée une fois celui-ci terminé ; l'interface client continue de fonctionner.
- Étape 4 : Si une étape échoue ou qu'un nouvel obstacle apparaît, le client peut recalculer l'itinéraire à partir de la position actuelle. Les tentatives sont limitées. Lorsqu'un timeout survient ou que la limite des mouvements observables au-delà de la cible est atteinte, le mouvement s'arrête avec 0.
- Étape 5 : Une fois le mouvement terminé, compare le X/Y/Z réel du client avec la cible. Les deux abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY et abs(Z-z)<=accuracyZ sont requis. Par exemple, pour la cible 1279/540/20 avec des tolérances 1 et 2 X=1278..1280, Y=539..541 conviennent, Z=18..22.
- La forme minimale contient six arguments : UO.MoveXYZ(1279,540,20,1,2,true). Des arguments supplémentaires sont ajoutés à droite dans le délai d'expiration de l'ordre, maxSteps, avoidMobiles, openDoors. Pour spécifier openDoors, les positions précédentes doivent également être réussies ; les espaces vides entre les virgules ne sont pas pris en charge.
- L'itinéraire appartient à la procédure qui l'a démarré : son arrêt d'urgence annule le trajet automatique restant. Si un autre parcours ou un autre utilisateur a déjà remplacé l'itinéraire, l'annulation du propriétaire précédent n'affecte pas le nouvel itinéraire. Les étapes déjà envoyées ne sont pas rappelées.
- SetBadLocation et SetBadObject sont utilisés comme instantané des interdictions du runtime actuel lorsque la route est démarrée. Ils sont sauvegardés lors de son recalcul interne. La modification ou l'effacement des listes affecte l'itinéraire suivant, plutôt que d'écraser celui déjà en cours.
- UO.LimitMove limite la distance à la destination : 2000 par défaut, zéro sans limite. Les limites cachées de 4096 pas/nœuds et 10000 nœuds sont supprimées. Le travail se déroule par tranches interruptibles. GetPathArray respecte le seuil d’endurance moveThroughNPC et moveOpenDoor.
- le délai d'attente est compté une fois la demande acceptée et inclut les parties ultérieures de recherche et de recalcul. Le 1/0 final vérifie les coordonnées réelles, pas seulement l'état de préparation du chemin.
- Le résultat prend en compte la position locale du client ; une correction ultérieure du serveur est toujours possible. L'exécution de commandes de mouvement concurrentes à partir de différentes routines modifie l'itinéraire global du personnage.
- Les paramètres moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost et moveBetweenTwoCorners affectent les performances. avoidMobiles/openDoors explicite remplacent les valeurs correspondantes pour cet appel.
- Le résultat 0 n'indique pas la cause exacte. Vérifiez les coordonnées, la connexion, l'endurance et le journal ; ne répétez pas le mouvement à l'infini sans UO.Wait et une limite de tentatives.
- Le pont principal enregistre le numéro de demande, les instances de joueur/Pathfinder/carte et l'index de la carte. Une nouvelle demande, un changement de contexte ou un refus définitif donne 0 ; la vérification est répétée après la lecture des coordonnées. Timeout et maxSteps arrêtent uniquement la requête enregistrée, pas une nouvelle route étrangère. Le Bloqué Temporaire, alors que la récupération est toujours active, ne perd pas la possession : l'attente continue. Pour les ponts hérités externes sans IApiMovementOwnershipBridge, le mécanisme compatible précédent est conservé.
- Lorsqu’il reste des pas sur l’itinéraire vers le point demandé et que la destination reste à atteindre, le client mesure le temps pendant lequel il peut envoyer un pas. Si aucun pas n’entre dans la file d’envoi après 2 secondes dans cet état, le client recalcule l’itinéraire depuis sa position actuelle vers la même destination. Le temps est compté quand la cadence autorise un pas, en dehors des pauses, des resynchronisations, des recherches d’itinéraire, des demandes de mouvement en attente et des animations de pas. Seule une réponse réelle du serveur confirme ou rejette un pas envoyé. Le `timeout` configuré, la limite `maxSteps` ou un arrêt manuel peuvent terminer la commande plus tôt.
- Le Pathfinder général stocke jusqu'à 8 interdictions directionnelles temporaires X/Y/Z pendant 2000 ms, uniquement en cas de mouvement rejeté de la requête active correspondante. La rotation, la séquence inconnue, la resynchronisation et la demande ancienne/étrangère ne créent pas une telle interdiction. Une nouvelle requête externe et la perte du contexte de la carte/du lecteur les effacent. La recherche de géométrie chargée tente de contourner la transition ; il ne s'agit pas de connaître tous les obstacles du serveur. Sans changer les X/Y/Z du lecteur, jusqu'à 8 recalculs internes sont autorisés avec une pause d'au moins 40 ms. Il n'y a pas de parcours complet ou ce budget est épuisé - le parcours se termine. La tâche de coordination se termine ensuite après avoir traité les étapes soumises ; mobile-Follow peut réessayer en raison de son retard.

<a name="uo-movexyz-scripts-c-autonomes"></a>
## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-movexyz-exemple-simple"></a>
### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-cellule-voisine-à-la-même-hauteur---script-direct"></a>
### 1. Cellule voisine à la même hauteur - script direct

**Paramètres et déroulement de l’exécution :**

- x/y/z est le point cible. accuracyXY=0 et accuracyZ=0 nécessitent une position précise.
- running=false - marcher. Si la surface adjacente a une hauteur différente, le résultat peut être 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-approchez-vous-dun-point-à-la-hauteur-souhaitée-et-vérifiez-le-résultat---fonction-script"></a>
### 2. Approchez-vous d'un point à la hauteur souhaitée et vérifiez le résultat - fonction script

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
return  RunScenario();
 object? RunScenario()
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
### 3. Courir avec des limites et une interdiction d'ouvrir les portes - classe de scénario

**Paramètres et déroulement de l’exécution :**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 des mouvements observés, avoidMobiles=true et openDoors=false.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-fonction-prête-à-lemploi-avec-commentaires-à-lintérieur-du-script---script-direct"></a>
### 4. Fonction prête à l'emploi avec commentaires à l'intérieur du script - script direct

**Paramètres et déroulement de l’exécution :**

- Les lignes avec # sont des commentaires C# : elles sont enregistrées lors de la copie et ne sont pas exécutées. L'exemple contient les deux parties nécessaires : la fonction GoToPoint et la procédure exécutable Main.
- Les six paramètres GoToPoint sont transmis à MoveXYZ sans modification. Quatre paramètres supplémentaires sont spécifiés dans la fonction : 8000 ms, 100 changements de position observés, traversée de caractères et ouverture de porte.
- À cet effet, 1279/540/20 avec des tolérances 1/2 X=1278..1280, Y=539..541, Z=18..22 conviennent. Un point situé à une autre altitude au-delà de 18..22 n'est pas considéré comme atteint.
- Il s'agit d'un wrapper autour de la commande réelle, et non d'une seconde implémentation de la recherche de chemin dans le script. Il n'appelle pas de GetPathArray supplémentaire et ne déclenche pas de tentatives infinies. Si cela n'est pas réalisé, la procédure appelante reçoit 0 et choisit une action supplémentaire.

<a name="uo-movexyz-vitesse-de-conduite-standard"></a>
## Vitesse de conduite standard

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-implémentation-de-la-commande"></a>
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](FR-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](FR-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](FR-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](FR-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](FR-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](FR-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](FR-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](FR-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](FR-Runtime-Helpers-B#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](FR-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
