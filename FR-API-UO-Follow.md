# UO.Follow

[Fonctions internes et code source](FR-Runtime-Movement-Internals#follow-request)

Follow applique UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners et un instantané de SetBadLocation/SetBadObject. La distance d’approche 0 est aussi valide pour les personnages ; elle est distincte de UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-signatures-c"></a>
## Signatures C#

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

Permet le suivi en arrière-plan du caractère chargé/NPC ou du mouvement vers le point X, Y, Z. Pendant le mouvement, le client vérifie les conditions d'arrêt transmises ; le script continue son exécution immédiatement après l'appel.

<a name="uo-follow-paramètres"></a>
## Paramètres

- `target` — Caractère série/NPC : int, chaîne hexadécimale/décimale, lasttarget ou nom préalablement enregistré via AddObject. Ce ne sont pas des graphic/type ou des coordonnées. Vous ne pouvez pas vous suivre ni suivre un objet. 0 cesse de suivre. Sans arguments, Follow() l'arrête également ; la vue n'apparaît pas.
- `distance` — Tolérance X/Y dans les cellules : maximum |dx| et |dy|. Pour le caractère int 0..18, par défaut 1 ; [UO.FollowAccuracyZ](FR-API-UO-FollowAccuracyZ) règle la tolérance Z, qui vaut 16 par défaut. Pour le point int 0..18, l'argument est requis : 0 nécessite un X/Y exact, 2 permet de s'arrêter dans deux cellules ; Z doit correspondre exactement. Une valeur non valide ne remplace pas le comportement précédent.
- `running` - Valeur compatible bool : true/1 - course, false/0 - marche ; la valeur par défaut est true. Les limites de vitesse, d'endurance, de paralysie et d'obstacles du serveur demeurent. L'indicateur n'accélère pas les étapes du serveur.
- `stopConditions` — Tableau facultatif de conditions d'arrêt : quatrième argument pour le caractère, sixième pour les coordonnées. Chaque élément est un tableau d'exactement trois valeurs [champ, comparaison, seuil]. le champ et la comparaison sont des chaînes, le seuil est int/double ; pour les drapeaux true/false (1/0) conviennent. Le déclenchement de TOUTE condition met fin à Follow (OR). Un tableau vide n'ajoute pas de conditions. Le nombre d'éléments n'est pas limité aux éléments fixes 3/5/10, mais est limité par la mémoire ; Les grandes listes sont vérifiées par morceaux. Les champs et unités autorisés sont répertoriés ci-dessous ; un champ inconnu, un opérateur ou une forme de tableau invalide provoque une erreur avant que l'ancien Follow ne soit remplacé.
- `x` - Uniquement les formulaires avec des arguments 5/6 : coordonnées du monde entier sur la carte actuelle, 0..65535 et à l'intérieur des limites de la carte chargée. Ce ne sont pas des coordonnées de fenêtre/gump ou serial. Il n'y a pas de transfert vers une autre carte.
- `y` - Uniquement les formulaires avec des arguments 5/6 : coordonnées du monde entier sur la carte actuelle, 0..65535 et à l'intérieur des limites de la carte chargée. Ce ne sont pas des coordonnées de fenêtre/gump ou serial. Il n'y a pas de transfert vers une autre carte.
- `z` — Passez `"all"` comme `z` pour accepter toute altitude accessible dans le rayon demandé autour de X et Y. Une valeur numérique de Z fixe l’altitude cible. La tolérance `height` s’applique uniquement à un Z numérique.

<a name="uo-follow-valeur-de-retour"></a>
## Valeur de retour

int 1 (true) — le mode suivant a été accepté par le client, ou une demande d'arrêt a été effectuée ; int 0 (false) - aucun personnage approprié n'est chargé, le joueur est indisponible/mort, la cible est hors de vue, la distance est incorrecte ou le client ne soutient pas l'équipe. Ce n'est pas le résultat de l'arrivée, ni serial, ni le nombre de pas. Dans C# utilisez if (result != 0) ou if (result == 1); le résultat est de type int, pas bool. Des erreurs de type/nom d'objet inconnu peuvent provoquer une erreur de script. Pour les coordonnées, 0 signifie également X/Y/Z invalide ou tolérance. 1 signifie accepter uniquement la tâche en arrière-plan ; l'arrivée et l'occupation future doivent encore être confirmées.

<a name="uo-follow-comportement"></a>
## Comportement

- Exactement un mode Follow par client : personnage ou coordonnées. Un appel réussi remplace à nouveau la cible et les paramètres. Un défi raté n'annule pas l'objectif précédent. Pour suivre un personnage, il doit déjà être dans la liste des Mobiles chargés dans ClientViewRange ; le point de coordonnées peut être plus éloigné que la vue.
- Lorsque vous atteignez une distance proche du personnage, la marche s'arrête, mais le mode reste activé et reprend le mouvement lorsque la cible s'éloigne. Près du point de repère, la tâche se termine si la tolérance X/Y et le Z exact sont respectés. La commande ne signale pas une accessibilité garantie de l'itinéraire lors de son lancement.
- Un appel à `UO.Follow()` ou `UO.Follow(0)` suffit à arrêter la tâche en cours. Les obstacles sont relevés au lancement d’un itinéraire. Les pas déjà envoyés au serveur peuvent encore être exécutés.
- Follow(), Follow(0), MoverStop(), un mouvement manuel de la souris/flèche, une nouvelle route de script ou le suivi d'un client standard arrêtera ce mode. TerminateAll/Terminate("all") l'arrête également. L'annulation d'un script propriétaire toujours en cours d'exécution l'arrête Follow.
- Un changement de carte ou de personnage, ou la mort du joueur, met fin aux deux modes. Une déconnexion suspend le `Follow` lancé par un script. Il peut reprendre sur la même carte avec le même personnage vivant si le script est toujours en cours et conserve le contrôle du déplacement. Après la connexion, le client recherche la cible absente par ID environ toutes les 250 ms, pendant 5 secondes au maximum. Une fois chargée, la cible doit être à portée de vue. Si la cible disparaît pendant que la connexion est active, relancez `Follow`.
- La fin normale ou l’annulation du script qui a lancé `Follow` arrête ce suivi. Le déplacement peut continuer quand l’IDE est fermé ou lorsque le script est en pause. Pour arrêter le déplacement avant la pause, appelez `UO.Follow(0)`.
- Pathfinder calcule le chemin en morceaux sur le flux de jeu ; une recherche incomplète n'est pas relancée. Pour mobile la mise à jour de l'itinéraire normal est limitée à 500 ms. Après un échec ou la fin d'un itinéraire sans approche, les trois premiers délais de nouvelle tentative sont de 1000 ms, puis de 2000, 4000 et d'un maximum de 5000 ms. Le compteur de rebonds est réinitialisé lorsque le joueur ou la cible X/Y/Z change ; changer la cible peut réduire l'attente jusqu'à 500 ms. Il n'y a pas de limite générale sur le nombre de répétitions pour une cible mobile disponible : le mode peut rester actif sans bouger, alors réglez-le sur écoulé ou arrêtez-le explicitement. La tâche de coordonnées se termine lorsque le chemin échoue complètement.
- Champs distance/temps : distance — distance actuelle jusqu'à la cible en cellules max(abs(dx),abs(dy)) ; hauteur — différence absolue Z en unités mondiales ; écoulé - millisecondes depuis que ce Follow a été accepté. distance > 12 s'arrête lorsque vous vous déplacez plus loin que 12 cellules, écoulé >= 30000 - après 30 secondes. Un Follow répété et réussi relance le compte à rebours.
- L'état de votre personnage : self.hp / self.mana / self.stam - valeurs actuelles ; self.hppercent / self.manapercent / self.stampercent - pourcentages 0..100 du maximum correspondant. Un maximum inconnu (<=0) signifie une valeur inconnue : la condition pour cette caractéristique n'est pas déclenchée, plutôt que de recevoir le 0 fictif.
- Champs logiques pour votre personnage : self.poisoned (empoisonné), self.paralyzed (paralysé), self.hidden (caché). Valeurs 1/0. Dans le tableau de conditions Follow, la règle pour le champ "self.paralysé" avec l'opérateur "=" et la valeur true cesse de suivre en cas de paralysie. Il s'agit du nom de chaîne du champ de règle, pas de la variable C# self.
- Champs cibles : target.dead - mobile mort, target.hidden - caché, target.visible - visible pour le client (pas CheckLOS), target.hp / target.hppercent - chargé HP/percent. Si HP max est inconnu, la condition HP échoue. Le serveur peut envoyer l'échelle relative HP du personnage de quelqu'un d'autre, donc hppercent est plus pratique pour cela.
- Champs cibles supplémentaires : target.notoriety - statut 0..7 (0 inconnu, 1 Innocent, 2 Allié, 3 Gris, 4 Criminel, 5 Ennemi, 6 Meurtrier, 7 Invulnérable) ; target.body — numérique graphic du corps. Ce ne sont pas des vêtements type. Par exemple target.notoriety != 2 arrête le suivi lorsque le statut d'allié est perdu.
- Une copie des conditions est capturée lors de l'appel, y compris les seuils numériques. La modification du tableau/variable source ne met pas à jour le mode ; répétez Follow avec le nouveau tableau. Le mode annulé ne reprend pas lui-même lorsque la condition n'est plus remplie.
- Les conditions sont vérifiées à la fois pendant le mouvement et lorsque le personnage se trouve déjà près de la cible. Une liste régulière comprenant jusqu'à 64 éléments est vérifiée dans une image de jeu, la vérification suivante n'a pas lieu avant 250 ms. Une liste plus grande - 64 éléments par image, puis une pause 250 ms. Le champ écoulé peut s'arrêter après le seuil pendant la durée du contrôle/trame : ce n'est pas un temporisateur précis.
- Tant que la première vérification de la liste entière n'est pas terminée, un nouvel itinéraire ne commence pas. Si la condition est déjà remplie, Follow renverra 1 pour la demande acceptée, puis s'arrêtera à la mise à jour sans la première étape. Des paquets de pas du mouvement précédent peuvent avoir déjà été envoyés.
- Les nouvelles conditions ne désactivent pas les raisons d'arrêt obligatoires : perte de cible/joueur/carte, décès du joueur, annulation du propriétaire, Terminate tout et mouvement manuel/autre. Le code du script n'est pas exécuté sur le fil de jeu ; Seules les valeurs locales répertoriées sont vérifiées.
- Formes de coordonnées : Follow(x,y,z,distance,course) et Follow(x,y,z,distance,course,stopConditions). Les cinq premiers arguments sont requis. Follow(x,y,z) n'est pas une notation abrégée pour les coordonnées : les trois arguments signifient toujours cible, distance, course.
- En mode coordonnées, la distance dans la condition signifie la distance restante le long de X/Y jusqu'au point, la hauteur est la différence absolue par rapport à son Z ; écoulé et tous les self.* fonctionnent comme d'habitude. Les champs target.* ne sont pas valides : le point n'a pas de HP, de corps ou de statut. Essayer de les transmettre provoque une erreur de script jusqu'à ce que l'ancien mode soit remplacé.
- Les conditions sont vérifiées avant le premier itinéraire, lors de son calcul et pendant le déplacement du personnage. Le déclenchement de n'importe quelle condition supprime la tâche et annule le chemin qui lui appartient. La fréquence et le traitement des grandes listes sont les mêmes que pour suivre un caractère ; les étapes déjà envoyées au serveur peuvent se terminer.
- La tâche de coordonnées se termine lorsque le point est atteint ou lorsque la recherche et le mouvement échouent/se terminent sans l'atteindre. Les tentatives infinies vers un point inaccessible ne sont pas déclenchées. Les recalculs internes normaux de Pathfinder pour les obstacles sont conservés. Une fois terminé, quitter l'emplacement ne reprend pas la tâche.
- Si Pathfinder a déjà envoyé les dernières étapes et terminé le chemin, mais que ces étapes sont toujours en cours d'exécution/en attente de confirmation, la tâche continue de vérifier les conditions. La file d'attente des étapes envoyées elle-même n'est pas effacée : elle doit être traitée par le mécanisme normal de déplacement et de confirmation du serveur.
- La liste peut être assemblée via List.Add à DO ... fin de boucle ou FOR puis transmise une fois à checks.ToArray() comme dernier argument du formulaire approprié. Il n'est pas nécessaire d'appeler à nouveau Follow à chaque itération : cela remplace le mode et réinitialise les temps écoulés. Le nombre de lignes n'est pas limité à un petit nombre, mais l'ensemble des champs pris en charge est limité aux champs répertoriés ci-dessus.
- Après 2000 ms sans changer les X/Y/Z du joueur, mobile-Follow peut redemander le chemin vers la cible stationnaire. La vérification est effectuée uniquement lorsque la prochaine échéance arrive, en dehors de la recherche, après la libération de Player.Steps et de la file d'attente Walker, et lorsque l'étape suivante est autorisée. Il n’y a aucun coût à avancer lentement et à attendre les confirmations ; Les étapes envoyées ne sont pas effacées. Coordonner Follow ne déclenche pas une telle répétition externe sans fin : la restauration de son chemin est gérée par le Pathfinder limité.
- Lorsqu’il reste des pas sur un itinéraire vers un personnage ou un point X/Y/Z et que la destination reste à atteindre, le client mesure le temps pendant lequel il peut envoyer un pas. Si aucun pas n’entre dans la file d’envoi après 2 secondes dans cet état, le client recalcule l’itinéraire depuis sa position actuelle vers la même destination. Le temps est compté quand la cadence autorise un pas, en dehors des pauses, des resynchronisations, des recherches d’itinéraire, des demandes de mouvement en attente et des animations de pas. Le client traite séparément le rejet d’un pas par le serveur.
- Le Pathfinder général stocke jusqu'à 8 interdictions directionnelles temporaires X/Y/Z pendant 2000 ms, uniquement en cas de mouvement rejeté de la requête active correspondante. La rotation, la séquence inconnue, la resynchronisation et la demande ancienne/étrangère ne créent pas une telle interdiction. Une nouvelle requête externe et la perte du contexte de la carte/du lecteur les effacent. La recherche de géométrie chargée tente de contourner la transition ; il ne s'agit pas de connaître tous les obstacles du serveur. Sans changer les X/Y/Z du lecteur, jusqu'à 8 recalculs internes sont autorisés avec une pause d'au moins 40 ms. Il n'y a pas de parcours complet ou ce budget est épuisé - le parcours se termine. La tâche de coordination se termine ensuite après avoir traité les étapes soumises ; mobile-Follow peut réessayer en raison de son retard.
- Le contrôleur compare le numéro de sa propre demande de mouvement, et non le fait AutoWalking : la fin naturelle du chemin n'est pas considérée comme une commande étrangère. StopOwnedPath transfère le numéro stocké vers StopAutoWalkIfRequestGeneration. La nouvelle requête externe met fin à l'ancien Follow ; l'arrêter n'annule pas le nouvel itinéraire de quelqu'un d'autre.

<a name="uo-follow-scripts-c-autonomes"></a>
## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

<a name="uo-follow-exemple-simple"></a>
### Exemple simple

Exécutez ce code dans un fichier `.csx` séparé. Les arguments sont visibles dans l’appel ; remplacez les noms, serials et adresses d’exemple par les vôtres.

Le résultat d’un seul appel est affiché dans le journal. Un nombre n’est pas converti en `bool` ; un tableau est affiché par son nombre d’éléments.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-exécuter-après-la-dernière-cible---script-direct"></a>
### 1. Exécuter après la dernière cible - script direct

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
### 2. Éloignez-vous de trois cases, puis arrêtez-vous - fonction de script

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
### 3. Limiter le temps de trajet et garantir son extinction - classe de scénario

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
### 4. Arrêtez-vous par distance, votre HP ou votre heure - script direct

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
### 5. Ajouter des conditions via une liste sans taille prédéfinie - fonction script

**Paramètres et déroulement de l’exécution :**

- On s'arrête si la cible a disparu/est morte/n'est plus Allié, qu'il ne reste plus que 5 d'endurance, ou que la différence en Z a dépassé 16. false signifie marcher. ToArray transmet une liste de lignes de condition ; la taille n'est pas précisée à l'avance. Si la cible n'est plus Allié, le mouvement ne commencera pas.

```csharp
return  RunScenario();
 object? RunScenario()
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
### 6. Suivez jusqu'à l'approche, puis désactivez complètement le mode - classe de scénario

**Paramètres et déroulement de l’exécution :**

- Distance maintenue 1, condition d'arrêt <=3 ; vérifier toutes les 250 ms peut remarquer une réalisation retardée. Le délai d'attente ms 15000 ne permet pas un suivi indéfiniment. Renvoyer Follow signifie toujours acceptation, sans atteindre trois cases.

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
### 7. Collecte des conditions dans DO ... fin de cycle : arrêt au statut 5 ou 6 - script direct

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
### 8. Expressions propres à la fin de la boucle UNTIL et un arrêt obligatoire à Enfin - fonction script

**Paramètres et déroulement de l’exécution :**

- StopEscort(leader, startedAt) renvoie bool-compatible 1/0 : cible au-delà de 12 cellules OU propre HP <=30 OU 30 secondes se sont écoulées. Ajouter || (une autre_condition); Pour une combinaison obligatoire de deux contrôles, utilisez (conditionA && conditionB). Inconnu HP peut être lu comme 0 ; l'exemple refuse alors de démarrer. Pendant que le script est en cours d'exécution, il vérifie les expressions environ toutes les 250 ms ; la pause du script met ces vérifications en pause. Enfin, distribue un arrêt en sortie/erreur normale ; L'annulation du propriétaire est également suivie par le client. Si la cible a disparu et que le client a déjà arrêté Follow, cette boucle se terminera selon ses propres conditions, au plus tard au contrôle du timeout. Pour travailler après la fin de la méthode, utilisez le quatrième argument, comme dans les exemples précédents.

```csharp
return  RunScenario();
 object? RunScenario()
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
### 9. Exécuter vers Exact X, Y, Z - Classe de script

**Paramètres et déroulement de l’exécution :**

- Cinq arguments : X=1445, Y=1690, Z=0, tolérance X/Y=0, run. Le retour 1 signifie acceptation et non arrivée déjà effectuée. Une fois sur place, la tâche s'éteindra complètement. Pour arrêter manuellement plus tôt, appelez UO.Follow(0).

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
### 10. Jusqu'à un point avec un arrêt selon votre HP, paralysie ou temps - un script direct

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
### 11. Aller au but, mais mettre fin à l'escorte trois cellules avant, c'est une fonction du script

**Paramètres et déroulement de l’exécution :**

- distance=0 dans l'appel spécifie une arrivée exacte, mais la condition distance<=3 termine la tâche plus tôt, lorsque le prochain contrôle remarque une telle distance. false signifie marcher. La différence Z>16 ou 20000 ms arrête également la tâche. La direction ne garantit pas la praticabilité ; remplacez le décalage par votre point d'itinéraire.

<a name="uo-follow-vitesse-de-conduite-standard"></a>
## Vitesse de conduite standard

Intervalle minimum de pas : marche - marche 400 ms, course 200 ms ; équitation - marche 200 ms, course 100 ms.

Il s'agit de limites client standard et non de paramètres automatiquement définis pour votre partition. La vitesse du serveur et les modes de vol sont comptés séparément. Les minuteries de script peuvent ralentir le mouvement, mais ne réduisent pas ces limites.

Les étapes, les itinéraires, Follow, les commandes souris/touches et la carte utilisent la file d'attente partagée du personnage. Le remplacement de l'itinéraire, le virage ou l'ajustement de la position par le serveur n'annule pas la pause restante après la demande d'étape. Après le délai, il n'y a pas de rafale rapide pour compenser les images perdues. L’attente de confirmation, les obstacles et une mauvaise communication peuvent ralentir le mouvement.

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-implémentation-de-la-commande"></a>
## Implémentation de la commande

C# distingue les majuscules. Utilisez le nom UO exact. Comparez les indicateurs numériques à 0 ; utilisez bool seulement si la signature renvoie bool.

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**Paramètres:** Aucun paramètre.

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**Paramètres:** `target` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**Paramètres:** `target` (Any), `distance` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**Paramètres:** `target` (Any), `distance` (Any), `running` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**Paramètres:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](FR-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](FR-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**Paramètres:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Résultat:** `int` / `Integer`.

**Pendant un appel:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](FR-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](FR-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>

## Altitude automatique

Passez `"all"` comme `z` pour accepter toute altitude accessible dans le rayon demandé autour de X et Y. Une valeur numérique de Z fixe l’altitude cible. La tolérance `height` s’applique uniquement à un Z numérique.

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
