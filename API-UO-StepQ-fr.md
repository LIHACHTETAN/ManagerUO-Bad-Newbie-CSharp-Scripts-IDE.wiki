# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande une étape dans la file d'attente ; le formulaire complémentaire peut attendre que la file d'attente se libère et soit confirmée.

## Syntaxe exacte

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## Paramètres

- `direction` — Direction 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. L'implémentation applique un &7; utilisez 0..7 pour plus de clarté.
- `run` — TRUE/1 - demande d'exécution, FALSE/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.
- `timeout` — Temps d'attente facultatif dans la file d'attente en ms. 0/negative n’attend pas la sortie ; avec waitForAck=TRUE et timeout=0, la confirmation est attendue avant 10000 ms. Si la valeur est positive, l'attente de confirmation reçoit une période distincte de même durée.
- `queue` — Indicateur facultatif, TRUE par défaut. FALSE envoie forcePacket lors de la demande d'une étape ; ne remplace pas les restrictions du serveur et n'efface pas la file d'attente accumulée.
- `waitForAck` — FALSE/absence - renvoie immédiatement le résultat de l'instruction. TRUE — attend la confirmation/le refus de l'étape envoyée.

## Retour

Integer sans waitForAck : 0..255 - sequence de la demande envoyée, y compris 0 valide ; 256 - tourner uniquement ; -2 - obstacle sur le client ; -1 - panne générale/file d'attente pleine/arrêt/endurance. Avec waitForAck=TRUE : 7 - confirmation, 5 - panne du serveur, 4 - timeout ; -1/-2/256 conservent la signification précédente. Le numéro 7 dans le formulaire sans attendre est sequence, pas une confirmation. Vérifier IF result n’est pas suffisant.

## Comportement

- Une équipe peut faire pivoter le personnage en premier ; cela ne signifie pas nécessairement passer à la case suivante.
- moveCheckStamina, moveExitOnDisconnect et moveOpenDoor sont pris en compte. L'interdiction du serveur et l'interdiction locale sont différentes.
- Ne répétez pas la commande en boucle sans analyser le résultat et WAIT : la file d'attente de mouvements et la vitesse du serveur sont limitées.
- Sans attendre, la commande ne confirme pas le changement de position. LastStepQUsedDoor montre une tentative d'ouverture de la porte, et non le résultat de l'étape.
- QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Register

Demande une étape dans la file d'attente ; le formulaire complémentaire peut attendre que la file d'attente se libère et soit confirmée.

Formulaires enregistrés :
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

Une équipe peut faire pivoter le personnage en premier ; cela ne signifie pas nécessairement passer à la case suivante.

Fragment testé C# :
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 2. QueueStep

QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `QueueStep`.

#### 3. StepControlled

QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `StepControlled`.

Integer sans waitForAck : 0..255 - sequence de la demande envoyée, y compris 0 valide ; 256 - tourner uniquement ; -2 - obstacle sur le client ; -1 - panne générale/file d'attente pleine/arrêt/endurance. Avec waitForAck=TRUE : 7 - confirmation, 5 - panne du serveur, 4 - timeout ; -1/-2/256 conservent la signification précédente. Le numéro 7 dans le formulaire sans attendre est sequence, pas une confirmation. Vérifier IF result n’est pas suffisant.


## Exemples

### Obtenez sequence sans attendre

```vb
# Obtenez sequence sans attendre
#
# Demande une étape dans la file d'attente ; le formulaire supplémentaire peut attendre que la file d'attente se libère et
# confirmation.
#
# Integer sans waitForAck : 0..255 - sequence de la demande envoyée, y compris 0 valide ; 256 —
# tourner seulement ; -2 - obstacle sur le client ; -1 - échec général/complet
# file d'attente/coupe/endurance. Avec waitForAck=TRUE : 7 - confirmation, 5 - panne du serveur, 4 -
# temps mort; -1/-2/256 conservent la signification précédente. Le numéro 7 sous la forme sans attendre est sequence, pas
# confirmation. Vérifier IF result n’est pas suffisant.

SUB Main()
    # direction=2 - E, run=FALSE. Deux arguments signifient un réglage normal sans attendre
    # confirmation.
    # sequence=0 est un succès de mise en scène acceptable ; sequence=256 signifie tourner.

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- direction=2 - E, run=FALSE. Deux arguments signifient un réglage normal sans attendre de confirmation.
- sequence=0 est un succès de mise en scène acceptable ; sequence=256 signifie tourner.

### Attendez la confirmation

```vb
# Attendez la confirmation
#
# Demande une étape dans la file d'attente ; le formulaire supplémentaire peut attendre que la file d'attente se libère et
# confirmation.
#
# Integer sans waitForAck : 0..255 - sequence de la demande envoyée, y compris 0 valide ; 256 —
# tourner seulement ; -2 - obstacle sur le client ; -1 - échec général/complet
# file d'attente/coupe/endurance. Avec waitForAck=TRUE : 7 - confirmation, 5 - panne du serveur, 4 -
# temps mort; -1/-2/256 conservent la signification précédente. Le numéro 7 sous la forme sans attendre est sequence, pas
# confirmation. Vérifier IF result n’est pas suffisant.

SUB Main()
    # direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
    # L'attente d'un siège puis la confirmation peuvent prendre jusqu'à deux intervalles 1500 ms. 256 nécessite
    # comptabilité séparée de la rotation.

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
- L'attente d'un siège puis la confirmation peuvent prendre jusqu'à deux intervalles 1500 ms. 256 nécessite une prise en compte distincte de la rotation.

### Traitez séparément le mur local

```vb
# Traitez séparément le mur local
#
# Demande une étape dans la file d'attente ; le formulaire supplémentaire peut attendre que la file d'attente se libère et
# confirmation.
#
# Integer sans waitForAck : 0..255 - sequence de la demande envoyée, y compris 0 valide ; 256 —
# tourner seulement ; -2 - obstacle sur le client ; -1 - échec général/complet
# file d'attente/coupe/endurance. Avec waitForAck=TRUE : 7 - confirmation, 5 - panne du serveur, 4 -
# temps mort; -1/-2/256 conservent la signification précédente. Le numéro 7 sous la forme sans attendre est sequence, pas
# confirmation. Vérifier IF result n’est pas suffisant.

SUB Main()
    # direction=6 - W, run=FALSE ; timeout=0 ne fait pas la queue ; queue=FALSE demande forcePacket,
    # waitForAck=FALSE.
    # ForcePacket ne donne pas le droit de traverser le mur. Pour -2, calculez plutôt un itinéraire différent.
    # réenvoi vers la même cellule.

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- direction=6 - W, run=FALSE ; timeout=0 ne fait pas la queue ; queue=FALSE demande forcePacket, waitForAck=FALSE.
- ForcePacket ne donne pas le droit de traverser le mur. Avec -2, calculez un itinéraire différent au lieu de l'envoyer à nouveau sur la même place.

## Vitesse normale de déplacement

Intervalle minimal par pas : à pied — marche 400 ms, course 200 ms ; monté — marche 200 ms, course 100 ms.

Ce sont les limites du client, pas des réglages du serveur détectés automatiquement. Les modes de vitesse du serveur et le vol sont traités séparément. Les temporisations du script peuvent ralentir le déplacement, sans abaisser ces limites.

Pas, trajets, Follow, souris/clavier et carte partagent la file du personnage. Changer de trajet, tourner ou recevoir une correction de position du serveur ne supprime pas le délai restant après une demande de pas. Un retard ne provoque pas une rafale de rattrapage. Confirmations, obstacles et mauvaise connexion peuvent ralentir le déplacement.

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
