# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.

## Syntaxe exacte

```text
UO.Move() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 - Pathfinder est actif ou des étapes restent dans la file d'attente d'animation des personnages ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Il ne s'agit pas du nombre de pas, du résultat de l'atteinte d'un objectif précédent ou du signe de tenir la souris.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- La commande lit uniquement l'état. Si le résultat est différent de zéro, le temporisateur compatible TicksAnim est mis à jour. Les étapes demandées par la souris/les touches sont également comptées tant qu'elles restent dans la file d'attente.
- Pour arrêter l'itinéraire automatique, utilisez MoverStop. MoveOff contrôle d'autres étapes du clavier.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Move

Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.

Formulaires enregistrés :
```text
UO.Move() -> Integer
```

La commande lit uniquement l'état. Si le résultat est différent de zéro, le temporisateur compatible TicksAnim est mis à jour. Les étapes demandées par la souris/les touches sont également comptées tant qu'elles restent dans la file d'attente.

Fragment testé C# :
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Move`.

#### 2. Move

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour arrêter l'itinéraire automatique, utilisez MoverStop. MoveOff contrôle d'autres étapes du clavier.

Fragment testé C# :
```csharp
public int Move() => IsMoving();
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Move`.

Integer 1 - Pathfinder est actif ou des étapes restent dans la file d'attente d'animation des personnages ; 0 - les deux sont manquants ou le personnage n'est pas chargé. Il ne s'agit pas du nombre de pas, du résultat de l'atteinte d'un objectif précédent ou du signe de tenir la souris.


## Exemples

### Afficher l'état

```vb
# Afficher l'état
#
# Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.
#
# Integer 1 - Pathfinder est actif ou des étapes restent dans la file d'attente d'animation des personnages ; 0 - les deux
# sont manquants ou le personnage n'est pas chargé. Ce n'est pas le nombre d'étapes, ni le résultat de la réalisation du précédent
# cibles et aucun signe de souris tenant.

SUB Main()
    # Il n'y a pas d'arguments.
    # 0 ne prouve pas que l'objectif ait été atteint : le parcours aurait pu être annulé.

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- 0 ne prouve pas que l'objectif ait été atteint : le parcours aurait pu être annulé.

### Attente limitée pour l'arrêt

```vb
# Attente limitée pour l'arrêt
#
# Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.
#
# Integer 1 - Pathfinder est actif ou des étapes restent dans la file d'attente d'animation des personnages ; 0 - les deux
# sont manquants ou le personnage n'est pas chargé. Ce n'est pas le nombre d'étapes, ni le résultat de la réalisation du précédent
# cibles et aucun signe de souris tenant.

SUB Main()
    # 100 attend 50 ms pour définir la limite approximative de 5 secondes.
    # L'exécution de cette vérification ne démarre ni n'arrête le mouvement.

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**Explication des paramètres et du déroulement:**

- 100 attend 50 ms pour définir la limite approximative de 5 secondes.
- L'exécution de cette vérification ne démarre ni n'arrête le mouvement.

### Arrêter l'itinéraire actif

```vb
# Arrêter l'itinéraire actif
#
# Lit s'il existe un itinéraire automatique ou des étapes de caractère qui ne sont pas encore terminées.
#
# Integer 1 - Pathfinder est actif ou des étapes restent dans la file d'attente d'animation des personnages ; 0 - les deux
# sont manquants ou le personnage n'est pas chargé. Ce n'est pas le nombre d'étapes, ni le résultat de la réalisation du précédent
# cibles et aucun signe de souris tenant.

SUB Main()
    # Move() vérifie l'activité, MoverStop() supprime la route.
    # Les paquets déjà envoyés peuvent toujours être confirmés par le serveur.

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Move() vérifie l'activité, MoverStop() supprime la route.
- Les paquets déjà envoyés peuvent toujours être confirmés par le serveur.

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
