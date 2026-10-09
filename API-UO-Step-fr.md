# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.

## Syntaxe exacte

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## Paramètres

- `Direction` — Direction 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. L'implémentation applique un &7; utilisez 0..7 pour plus de clarté.
- `Running` — TRUE/1 - demande d'exécution, FALSE/0 - étape. Les retards de mouvement du serveur persistent ; Ce n'est pas un multiplicateur de vitesse.

## Retour

Integer : 7 - l'étape est confirmée ou seul un tour est effectué ; 5 - le serveur a rejeté l'étape ; 4 — le délai de confirmation a expiré (jusqu'à 10000 ms) ; 3 - étape bloquée par le client ; 2 - la file d'attente est pleine ; 0 - panne générale, arrêt ou endurance insuffisante. Il ne s'agit pas de true/false : par exemple, un code différent de zéro 5 signifie un échec.

## Comportement

- Une équipe peut faire pivoter le personnage en premier ; cela ne signifie pas nécessairement passer à la case suivante.
- moveCheckStamina, moveExitOnDisconnect et moveOpenDoor sont pris en compte. L'interdiction du serveur et l'interdiction locale sont différentes.
- Ne répétez pas la commande en boucle sans analyser le résultat et WAIT : la file d'attente de mouvements et la vitesse du serveur sont limitées.
- QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.

Formulaires enregistrés :
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

Une équipe peut faire pivoter le personnage en premier ; cela ne signifie pas nécessairement passer à la case suivante.

Fragment testé C# :
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. IsOnline

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

moveCheckStamina, moveExitOnDisconnect et moveOpenDoor sont pris en compte. L'interdiction du serveur et l'interdiction locale sont différentes.

Fragment testé C# :
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `IsOnline`.

#### 3. OpenDoor

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Ne répétez pas la commande en boucle sans analyser le résultat et WAIT : la file d'attente de mouvements et la vitesse du serveur sont limitées.

Fragment testé C# :
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `OpenDoor`.

#### 4. Step

QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Step`.

#### 5. QueueStep

QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `QueueStep`.

Integer : 7 - l'étape est confirmée ou seul un tour est effectué ; 5 - le serveur a rejeté l'étape ; 4 — le délai de confirmation a expiré (jusqu'à 10000 ms) ; 3 - étape bloquée par le client ; 2 - la file d'attente est pleine ; 0 - panne générale, arrêt ou endurance insuffisante. Il ne s'agit pas de true/false : par exemple, un code différent de zéro 5 signifie un échec.


## Exemples

### Étape vers l'Est

```vb
# Étape vers l'Est
#
# Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.
#
# Integer : 7 - l'étape est confirmée ou seul un tour est effectué ; 5 - le serveur a rejeté l'étape ; 4 —
# le délai de confirmation a expiré (jusqu'à 10000 ms) ; 3 - étape bloquée par le client ; 2 - file d'attente
# surpeuplé; 0 - panne générale, arrêt ou endurance insuffisante. Ce n'est pas true/false :
# par exemple, un code différent de zéro 5 signifie un échec.

SUB Main()
    # Direction=2 - E, Running=FALSE - étape.
    # Le code exact 7 est vérifié ; Pour confirmer le mouvement, comparez X/Y avant et après.

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Direction=2 - E, Running=FALSE - étape.
- Le code exact 7 est vérifié ; Pour confirmer le mouvement, comparez X/Y avant et après.

### Distinguer la rotation de la translation

```vb
# Distinguer la rotation de la translation
#
# Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.
#
# Integer : 7 - l'étape est confirmée ou seul un tour est effectué ; 5 - le serveur a rejeté l'étape ; 4 —
# le délai de confirmation a expiré (jusqu'à 10000 ms) ; 3 - étape bloquée par le client ; 2 - file d'attente
# surpeuplé; 0 - panne générale, arrêt ou endurance insuffisante. Ce n'est pas true/false :
# par exemple, un code différent de zéro 5 signifie un échec.

SUB Main()
    # Direction = 0 - N. Les coordonnées sont lues avant et après l'appel.
    # Une position constante est possible en cas de virage ou de panne, donc result est nécessaire séparément.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Direction = 0 - N. Les coordonnées sont lues avant et après l'appel.
- Une position constante est possible en cas de virage ou de panne, donc result est nécessaire séparément.

### Gérer les pannes de serveur lors de l'exécution

```vb
# Gérer les pannes de serveur lors de l'exécution
#
# Demande une seule étape/rotation et, si une étape a été envoyée, attend la confirmation du serveur.
#
# Integer : 7 - l'étape est confirmée ou seul un tour est effectué ; 5 - le serveur a rejeté l'étape ; 4 —
# le délai de confirmation a expiré (jusqu'à 10000 ms) ; 3 - étape bloquée par le client ; 2 - file d'attente
# surpeuplé; 0 - panne générale, arrêt ou endurance insuffisante. Ce n'est pas true/false :
# par exemple, un code différent de zéro 5 signifie un échec.

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # Code 5 - panne du serveur. WAIT=250 ms spécifie une pause de script et ne garantit pas que le prochain
    # la tentative sera couronnée de succès.

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Direction=4 — S, Running=TRUE.
- Code 5 - panne du serveur. WAIT=250 ms met le script en pause et ne garantit pas que la prochaine tentative réussira.

## Vitesse normale de déplacement

Intervalle minimal par pas : à pied — marche 400 ms, course 200 ms ; monté — marche 200 ms, course 100 ms.

Ce sont les limites du client, pas des réglages du serveur détectés automatiquement. Les modes de vitesse du serveur et le vol sont traités séparément. Les temporisations du script peuvent ralentir le déplacement, sans abaisser ces limites.

Pas, trajets, Follow, souris/clavier et carte partagent la file du personnage. Changer de trajet, tourner ou recevoir une correction de position du serveur ne supprime pas le délai restant après une demande de pas. Un retard ne provoque pas une rafale de rattrapage. Confirmations, obstacles et mauvaise connexion peuvent ralentir le déplacement.

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
