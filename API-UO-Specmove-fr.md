# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Transmet la requête en une étape directement à bridge.

## Syntaxe exacte

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## Paramètres

- `direction` — Integer; direction et 7 donnent 0..7 N, NE, E, SE, S, SW, W, NW.
- `running` — Integer Boolean en option : 0/aucun - marche, non nul - course.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- ExecuteLegacyManualAlias appelle bridge.Step(direction & 7, running != 0) et abandonne tout le statut 0/2/3/4/5/7 ; le résultat public est Unit. C’est un pas/une rotation, pas un trajet. L’attente interne de Step jusqu’à 10000 ms reste, mais le script ne reçoit aucun code de confirmation/refus/délai dépassé.
- La succursale ne remplit pas les conditions runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de UO.Step. bridge/Player.Walk lui-même et le serveur vérifient toujours le mouvement.
- QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias appelle bridge.Step(direction & 7, running != 0) et abandonne tout le statut 0/2/3/4/5/7 ; le résultat public est Unit. C’est un pas/une rotation, pas un trajet. L’attente interne de Step jusqu’à 10000 ms reste, mais le script ne reçoit aucun code de confirmation/refus/délai dépassé.

ExecuteLegacyManualAlias appelle bridge.Step(direction&7,running!=0), puis rejette le 1/0 renvoyé. Il s'agit d'une étape, pas d'un chemin vers une coordonnée.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

```text
0 / 2 / 3 / 4 / 5 / 7
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Step`.

#### 3. QueueStep

QueueStep vérifie joueur, connexion, direction, file, cadence et passage local sur le thread du jeu. Chaque appel conserve les générations Confirm/Deny de son sequence et Walker avant Player.Walk, puis renvoie Result avec cet instantané. Step et StepControlled en attente comparent cette paire propre, pas des champs communs remplacés par une autre demande ; remplacer joueur/Walker termine l’attente par un échec général. La confirmation d’une autre commande ne confirme pas ce pas. Une rotation sans déplacement reste distincte.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `QueueStep`.

La succursale ne remplit pas les conditions runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de UO.Step. bridge/Player.Walk lui-même et le serveur vérifient toujours le mouvement.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Transmet la requête en une étape directement à bridge.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Transmet la requête en une étape directement à bridge.

    # Transmet la requête en une étape directement à bridge.
    UO.Specmove(0)
End Sub
```

**Explication des paramètres et du déroulement:**

- Transmet la requête en une étape directement à bridge.

### Option explicite

```vb
# Option explicite
#
# Transmet la requête en une étape directement à bridge.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # ExecuteLegacyManualAlias appelle bridge.Step(direction&7,running!=0), puis rejette
    # a renvoyé 1/0. Il s'agit d'une étape, pas d'un chemin vers une coordonnée.

    # ExecuteLegacyManualAlias appelle bridge.Step(direction&7,running!=0), puis rejette le 1/0 renvoyé. Il s'agit d'une étape, pas d'un chemin vers une coordonnée.
    UO.Specmove(2, 1)
End Sub
```

**Explication des paramètres et du déroulement:**

- ExecuteLegacyManualAlias appelle bridge.Step(direction&7,running!=0), puis rejette le 1/0 renvoyé. Il s'agit d'une étape, pas d'un chemin vers une coordonnée.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Transmet la requête en une étape directement à bridge.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # La succursale ne remplit pas les conditions runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de
    # UO.Step. bridge/Player.Walk lui-même et le serveur vérifient toujours le mouvement.

    # La succursale ne remplit pas les conditions runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de UO.Step. bridge/Player.Walk lui-même et le serveur vérifient toujours le mouvement.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**Explication des paramètres et du déroulement:**

- La succursale ne remplit pas les conditions runtime MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor de UO.Step. bridge/Player.Walk lui-même et le serveur vérifient toujours le mouvement.

## Vitesse normale de déplacement

Intervalle minimal par pas : à pied — marche 400 ms, course 200 ms ; monté — marche 200 ms, course 100 ms.

Ce sont les limites du client, pas des réglages du serveur détectés automatiquement. Les modes de vitesse du serveur et le vol sont traités séparément. Les temporisations du script peuvent ralentir le déplacement, sans abaisser ces limites.

Pas, trajets, Follow, souris/clavier et carte partagent la file du personnage. Changer de trajet, tourner ou recevoir une correction de position du serveur ne supprime pas le délai restant après une demande de pas. Un retard ne provoque pas une rafale de rattrapage. Confirmations, obstacles et mauvaise connexion peuvent ralentir le déplacement.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
