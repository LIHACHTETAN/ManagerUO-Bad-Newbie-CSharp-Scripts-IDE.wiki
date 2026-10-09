# UO.Disarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vide les couches de mains 1 et 2 : armes et bouclier, sans toucher aux vêtements.

## Syntaxe exacte

```text
UO.Disarm() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Objets chargés et main de déplacement libre requis. Retirer exige le vrai sac de self, sans repli vers GrabBag. Objets absents, détruits ou inadaptés : refus. UnequipItems ne retire pas les objets d’autrui. Le lot n’est pas une transaction atomique.
- EquipItems/UnequipItems appliquent DressSpeed après une demande acceptée avant l’élément suivant ; Disarm/Undress après chaque couche occupée. Un retrait accepté respecte aussi DropDelay. Les autres runtimes restent inchangés ; accélérer ne contourne pas le serveur.
- Une mauvaise arité, un nom de couche inconnu ou une valeur non convertible peuvent provoquer une erreur de script au lieu de 0. Les instantanés ne contiennent que les données chargées. ChangeAndConfirm utilise layer=1 pour la main droite ; fournir la vraie couche d’un autre objet.
- Pour un tableau, 1 signifie que toutes les opérations sont acceptées. Un refus donne 0 ; les éléments suivants sont traités sans annulation des précédents. Tableau vide : 1 sans action. Disarm/Undress donnent aussi 1 si les couches sont déjà vides ; échec partiel : 0.
- [UO.EquipItems](API-UO-EquipItems-fr) · [UO.UnequipItems](API-UO-UnequipItems-fr) · [UO.DressSpeed](API-UO-DressSpeed-fr) · [UO.DropDelay](API-UO-DropDelay-fr) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-fr)

### Fonctions internes : de l’appel au résultat

Le runtime résout les IDs et appelle le bridge. Objet, couche, propriétaire et envoi sont contrôlés sur le thread du jeu. EquipItem lit ItemData.Layer ; GetLayer indique toujours la couche actuelle. UnequipExpected vérifie l’ID exact de self et son sac. Un échec PickUp ne doit pas déposer un autre objet tenu.

#### 1. Unequip

Vide les couches de mains 1 et 2 : armes et bouclier, sans toucher aux vêtements.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Unequip`.

#### 2. UnequipExpected

Le runtime résout les IDs et appelle le bridge. Objet, couche, propriétaire et envoi sont contrôlés sur le thread du jeu. EquipItem lit ItemData.Layer ; GetLayer indique toujours la couche actuelle. UnequipExpected vérifie l’ID exact de self et son sac. Un échec PickUp ne doit pas déposer un autre objet tenu.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UnequipExpected`.

#### 3. PickUp

Ici PickUp reçoit la quantité totale, vérifie la main, l’état du personnage et l’objet, puis envoie la demande de prise. Le chemin général à la souris peut aussi ouvrir une fenêtre de séparation de pile.

C# bool : true signifie acceptation locale (le chemin souris peut ouvrir une fenêtre de séparation), false signifie refus ; aucune confirmation serveur.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `PickUp`.

#### 4. DropItem

DropItem vérifie le serial tenu et la destination, envoie la demande de déplacement et définit ItemHold.Dropped. TryMoveItemRequest vérifie le résultat ; UnequipExpected l’utilise pour sa réponse 1/0.

C# void : aucune valeur renvoyée.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `DropItem`.




## Exemples

### Disarm — Un objet ou une couche

```vb
# Disarm — Un objet ou une couche
#
# Vide les couches de mains 1 et 2 : armes et bouclier, sans toucher aux vêtements.
#
# Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation
# serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel
# après sa réponse.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # Sélectionner d’abord un objet adapté : lasttarget donne son ID. La couche 1 d’Equip/WearItem
    # exige une arme de main droite. Unequip(1) vide cette main ; Disarm/Undress ont des couches
    # fixes. Pas de répétition automatique après refus.

    RETURN UO.Disarm()
END SUB
```

**Explication des paramètres et du déroulement:**

- Sélectionner d’abord un objet adapté : lasttarget donne son ID. La couche 1 d’Equip/WearItem exige une arme de main droite. Unequip(1) vide cette main ; Disarm/Undress ont des couches fixes. Pas de répétition automatique après refus.

### Disarm — Deux objets et IDs conservés

```vb
# Disarm — Deux objets et IDs conservés
#
# Vide les couches de mains 1 et 2 : armes et bouclier, sans toucher aux vêtements.
#
# Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation
# serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel
# après sa réponse.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # 0x0F5E est un exemple d’épée, 0x1B76 de bouclier. FindType cherche dans le sac chargé ; ASC
    # convertit l’ID hexadécimal. Le retrait lit vos couches actuelles. L’absence d’un objet requis
    # termine le scénario. Le tableau contient deux IDs, chaque objet déplacé entier.

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    RETURN UO.Disarm()
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0F5E est un exemple d’épée, 0x1B76 de bouclier. FindType cherche dans le sac chargé ; ASC convertit l’ID hexadécimal. Le retrait lit vos couches actuelles. L’absence d’un objet requis termine le scénario. Le tableau contient deux IDs, chaque objet déplacé entier.

### Disarm — Fonction complète avec attente bornée

```vb
# Disarm — Fonction complète avec attente bornée
#
# Vide les couches de mains 1 et 2 : armes et bouclier, sans toucher aux vêtements.
#
# Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation
# serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel
# après sa réponse.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # ChangeAndConfirm appelle une fois, puis vérifie l’état jusqu’à 20 fois avec des pauses de 100
    # ms. 1 : état souhaité observé ; 0 : refus ou délai expiré. Résultat du helper, pas une
    # nouvelle fonction native. L’appel d’action peut lui-même prendre du temps.

    RETURN ChangeAndConfirm()
END SUB

FUNCTION ChangeAndConfirm()
    IF NOT UO.Disarm() THEN
        RETURN 0
    END IF
    DIM layers[1]
    layers[0] = 1
    layers[1] = 2
    FOR attempt = 1 TO 20
        VAR empty = TRUE
        FOR i = 0 TO GetArrayLength(layers) - 1
            IF UO.ObjAtLayerEx(layers[i], UO.Self()) <> 0 THEN
                empty = FALSE
            END IF
        NEXT
        IF empty THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ChangeAndConfirm appelle une fois, puis vérifie l’état jusqu’à 20 fois avec des pauses de 100 ms. 1 : état souhaité observé ; 0 : refus ou délai expiré. Résultat du helper, pas une nouvelle fonction native. L’appel d’action peut lui-même prendre du temps.

---

[ru](API-UO-Disarm) · [en](API-UO-Disarm-en) · [uk](API-UO-Disarm-uk) · [de](API-UO-Disarm-de) · [fr](API-UO-Disarm-fr) · [it](API-UO-Disarm-it) · [es](API-UO-Disarm-es) · [zh-tw](API-UO-Disarm-zh-tw) · [ja](API-UO-Disarm-ja) · [ko](API-UO-Disarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
