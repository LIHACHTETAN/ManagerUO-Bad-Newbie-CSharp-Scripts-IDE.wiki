# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le démontage si le personnage est actuellement monté.

## Syntaxe exacte

```text
UO.Dismount() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne distincte, ne comparez pas le résultat avec 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

## Comportement

- La commande envoie une requête pour utiliser l'objet de protocole UO (0x06), sans émulation de souris. Il contourne le gestionnaire d'interface commun double-click : dans war mode, la requête n'est pas remplacée par une attaque.
- L'état du support est lu à partir de la couche 25. Cela change après les données du serveur ; le retour du commandement ne confirme pas l'achèvement de l'atterrissage/débarquement.
- Les requêtes mount/dismount répétées sont temporairement fusionnées : jusqu'à ce que le calque change, que le caractère change ou que les secondes 5 expirent, une nouvelle requête n'est pas envoyée. Cela protège contre la duplication entre les scripts.
- Si le personnage est absent, hors jeu ou pour un personnage mort, la requête n'est pas envoyée. Les règles finales concernant la propriété, la disponibilité et les sièges sont déterminées par le serveur.
- Si la couche 25 est vide, il n'y a pas de requête et paperdoll ne s'ouvre pas. L'utilitaire boat item avec graphic 0x3E96 ne compte pas comme une monture normale pour cette équipe.
- UO.Exec("dismount") appelle le même gestionnaire et utilise la même protection contre la relecture. Vous ne pouvez pas passer de paramètres dans la ligne dismount : un argument supplémentaire provoque une erreur et n'envoie pas la requête.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. ExecuteLegacyManualAlias

La branche Dismount appelle la méthode dédiée bridge.Dismount.

Le commun UseObject/GameActions.DoubleClick n’est pas utilisé.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

Transfère une demande de flux de jeu au BasicMountController général.

Le contrôleur vérifie le joueur, la couche, la cible et la demande précédente en attente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

Pour une demande valide, mémorise le personnage/le calque actuel et l'heure.

Passe serial à Send_DoubleClick - le nom de la fonction du package 0x06. Le calque lui-même ne change pas.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

L'exemple d'attente ci-dessous est limité dans le temps et teste un état observable ; le serveur peut échouer.


## Exemples

### Demander le démontage

```vb
# Demander le démontage
#
# Demande le démontage si le personnage est actuellement monté.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne distincte, ne comparez pas le
# résultat avec 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

SUB Main()
    # Il n'y a pas de paramètres. Il n'y a pas non plus de valeur de retour.

    # Si le calque 25 est vide, la commande n'envoie rien.
    UO.Dismount()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas de paramètres. Il n'y a pas non plus de valeur de retour.

### Vérifier la disponibilité de l'élément de montage avant de demander

```vb
# Vérifier la disponibilité de l'élément de montage avant de demander
#
# Demande le démontage si le personnage est actuellement monté.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne distincte, ne comparez pas le
# résultat avec 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

SUB Main()
    # ridden - ID de l'élément de couche, pas la cible pour appeler à nouveau Mount. Dismount ne
    # prend aucun argument.

    # ridden - ID de l'élément de couche, pas la cible pour appeler à nouveau Mount. Dismount ne prend aucun argument.
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**Explication des paramètres et du déroulement:**

- ridden - ID de l'élément de couche, pas la cible pour appeler à nouveau Mount. Dismount ne prend aucun argument.

### Fonction d'attente de couche vide complète

```vb
# Fonction d'attente de couche vide complète
#
# Demande le démontage si le personnage est actuellement monté.
#
# Unit - Il n'y a pas de valeur de retour. Appelez sur une ligne distincte, ne comparez pas le
# résultat avec 1/TRUE. Vérifiez la couche 25 une fois que le serveur a répondu.

SUB Main()
    # Helper renvoie TRUE si le calque est déjà vide ou est devenu vide dans les délais attendus. Il
    # n’envoie pas plus d’une demande.
    # Il s'agit d'une vérification de l'état du client après la réponse du serveur, et non de la
    # valeur de retour de UO.Dismount.

    # Helper renvoie TRUE si le calque est déjà vide ou est devenu vide dans les délais attendus. Il n’envoie pas plus d’une demande.
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- Helper renvoie TRUE si le calque est déjà vide ou est devenu vide dans les délais attendus. Il n’envoie pas plus d’une demande.
- Il s'agit d'une vérification de l'état du client après la réponse du serveur, et non de la valeur de retour de UO.Dismount.

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
