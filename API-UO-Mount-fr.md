# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande de monter la monture/l'élément sélectionné.

## Syntaxe exacte

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## Paramètres

- `mount` — Cibles serial en option. Sans argument, LastTarget est pris. Il s'agit de ID, et non de graphic/type. Un mobile actif doit être chargé et localisé au maximum à une cellule ; l'objet doit être dans l'inventaire du personnage (par exemple, ethereal mount). Un élément arbitraire de l'inventaire ne devient pas montable : c'est le serveur qui décide.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne distincte, ne comparez pas le résultat avec 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

## Comportement

- La commande envoie une requête pour utiliser l'objet de protocole UO (0x06), sans émulation de souris. Il contourne le gestionnaire d'interface commun double-click : dans war mode, la requête n'est pas remplacée par une attaque.
- L'état du support est lu à partir de la couche 25. Cela change après les données du serveur ; le retour du commandement ne confirme pas l'achèvement de l'atterrissage/débarquement.
- Les requêtes mount/dismount répétées sont temporairement fusionnées : jusqu'à ce que le calque change, que le caractère change ou que les secondes 5 expirent, une nouvelle requête n'est pas envoyée. Cela protège contre la duplication entre les scripts.
- Si le personnage est absent, hors jeu ou pour un personnage mort, la requête n'est pas envoyée. Les règles finales concernant la propriété, la disponibilité et les sièges sont déterminées par le serveur.
- Si le personnage est déjà monté, la cible est 0/self, détruite, morte ou indisponible dans les conditions spécifiées, la requête n'est pas envoyée. L'objet au sol est rejeté.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

La branche Mount appelle la méthode dédiée bridge.Mount.

Le commun UseObject/GameActions.DoubleClick n’est pas utilisé.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

Transfère une demande de flux de jeu au BasicMountController général.

Le contrôleur vérifie le joueur, la couche, la cible et la demande précédente en attente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

Pour une demande valide, mémorise le personnage/le calque actuel et l'heure.

Passe serial à Send_DoubleClick - le nom de la fonction du package 0x06. Le calque lui-même ne change pas.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

L'exemple d'attente ci-dessous est limité dans le temps et teste un état observable ; le serveur peut échouer.


## Exemples

### Atterrissage sur lasttarget sans paramètres

```vb
# Atterrissage sur lasttarget sans paramètres
#
# Demande de monter la monture/l'élément sélectionné.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée, ne comparez pas le résultat avec
# 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

SUB Main()
    # Aucun argument : LastTarget est utilisé. Print ne confirme pas le consentement du serveur.

    # Tout d'abord, sélectionnez votre monture comme jeu target.
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**Explication des paramètres et du déroulement:**

- Aucun argument : LastTarget est utilisé. Print ne confirme pas le consentement du serveur.

### Passez ID explicite et vérifiez la couche

```vb
# Passez ID explicite et vérifiez la couche
#
# Demande de monter la monture/l'élément sélectionné.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée, ne comparez pas le résultat avec
# 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

SUB Main()
    # mount=target, le numéro 25 fait référence au propre calque de caractères. Si déjà roulez, nouvelle demande
    # pas requis.

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- mount=target, le numéro 25 fait référence au propre calque de caractères. Si vous roulez déjà, une nouvelle demande n'est pas nécessaire.

### Fonctionnalité complète avec attente limitée

```vb
# Fonctionnalité complète avec attente limitée
#
# Demande de monter la monture/l'élément sélectionné.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne séparée, ne comparez pas le résultat avec
# 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

SUB Main()
    # target - Cibles ID. Une requête, puis attendez 20 pour 50 ms. TRUE/FALSE renvoie notre
    # helper, UO.Mount lui-même renvoie Unit.
    # FALSE signifie que la couche n'est pas apparue dans ce délai ; une réponse tardive du serveur est toujours possible.

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- target - Cibles ID. Une requête, puis attendez 20 pour 50 ms. TRUE/FALSE renvoie notre helper, UO.Mount lui-même renvoie Unit.
- FALSE signifie que la couche n'est pas apparue dans ce délai ; une réponse tardive du serveur est toujours possible.

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
