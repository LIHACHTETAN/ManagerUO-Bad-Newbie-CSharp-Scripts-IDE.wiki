# UO.Equip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Équipe l’objet choisi sur la couche indiquée de votre personnage.

## Syntaxe exacte

```text
UO.Equip(Layer:Any, ObjID:Any) -> Any
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
```

## Paramètres

- `layer` — Numéro de couche : 1 main droite, 2 main gauche. Equip/Unequip acceptent aussi "Rhand" et les autres noms ; WearItem utilise un nombre. Doit correspondre à la couche portable, pas au graphic ni à un ID.
- `Layer` — Numéro de couche : 1 main droite, 2 main gauche. Equip/Unequip acceptent aussi "Rhand" et les autres noms ; WearItem utilise un nombre. Doit correspondre à la couche portable, pas au graphic ni à un ID.
- `id` — ID d’un objet chargé : entier, chaîne hexadécimale, "lasttarget" ou nom AddObject. Pas un type. L’exemple cherche le graphic 0x0F5E puis utilise son ID.
- `ObjID` — ID d’un objet chargé : entier, chaîne hexadécimale, "lasttarget" ou nom AddObject. Pas un type. L’exemple cherche le graphic 0x0F5E puis utilise son ID.

## Retour

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Objets chargés et main de déplacement libre requis. Retirer exige le vrai sac de self, sans repli vers GrabBag. Objets absents, détruits ou inadaptés : refus. UnequipItems ne retire pas les objets d’autrui. Le lot n’est pas une transaction atomique.
- EquipItems/UnequipItems appliquent DressSpeed après une demande acceptée avant l’élément suivant ; Disarm/Undress après chaque couche occupée. Un retrait accepté respecte aussi DropDelay. Les autres runtimes restent inchangés ; accélérer ne contourne pas le serveur.
- Une mauvaise arité, un nom de couche inconnu ou une valeur non convertible peuvent provoquer une erreur de script au lieu de 0. Les instantanés ne contiennent que les données chargées. ChangeAndConfirm utilise layer=1 pour la main droite ; fournir la vraie couche d’un autre objet.
- [UO.EquipItems](API-UO-EquipItems-fr) · [UO.UnequipItems](API-UO-UnequipItems-fr) · [UO.DressSpeed](API-UO-DressSpeed-fr) · [UO.DropDelay](API-UO-DropDelay-fr) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-fr)

### Fonctions internes : de l’appel au résultat

Le runtime résout les IDs et appelle le bridge. Objet, couche, propriétaire et envoi sont contrôlés sur le thread du jeu. EquipItem lit ItemData.Layer ; GetLayer indique toujours la couche actuelle. UnequipExpected vérifie l’ID exact de self et son sac. Un échec PickUp ne doit pas déposer un autre objet tenu.

#### 1. Equip

Équipe l’objet choisi sur la couche indiquée de votre personnage.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Equip`.

#### 2. TryEquipItem

Le runtime résout les IDs et appelle le bridge. Objet, couche, propriétaire et envoi sont contrôlés sur le thread du jeu. EquipItem lit ItemData.Layer ; GetLayer indique toujours la couche actuelle. UnequipExpected vérifie l’ID exact de self et son sac. Un échec PickUp ne doit pas déposer un autre objet tenu.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `TryEquipItem`.

#### 3. PickUp

Ici PickUp reçoit la quantité totale, vérifie la main, l’état du personnage et l’objet, puis envoie la demande de prise. Le chemin général à la souris peut aussi ouvrir une fenêtre de séparation de pile.

C# bool : true signifie acceptation locale (le chemin souris peut ouvrir une fenêtre de séparation), false signifie refus ; aucune confirmation serveur.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `PickUp`.

#### 4. Equip

Equip vérifie l’objet portable tenu, envoie la demande d’équipement et définit ItemHold.Dropped. TryEquipItem lit ce drapeau pour produire le résultat UO.

C# void : aucune valeur renvoyée.

Source du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `Equip`.




## Exemples

### Equip — Un objet ou une couche

```vb
# Equip — Un objet ou une couche
#
# Équipe l’objet choisi sur la couche indiquée de votre personnage.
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

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.Equip(1, item)
END SUB
```

**Explication des paramètres et du déroulement:**

- Sélectionner d’abord un objet adapté : lasttarget donne son ID. La couche 1 d’Equip/WearItem exige une arme de main droite. Unequip(1) vide cette main ; Disarm/Undress ont des couches fixes. Pas de répétition automatique après refus.

### Equip — Deux objets et IDs conservés

```vb
# Equip — Deux objets et IDs conservés
#
# Équipe l’objet choisi sur la couche indiquée de votre personnage.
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

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Equip(1, first)
    VAR secondOk = UO.Equip(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0F5E est un exemple d’épée, 0x1B76 de bouclier. FindType cherche dans le sac chargé ; ASC convertit l’ID hexadécimal. Le retrait lit vos couches actuelles. L’absence d’un objet requis termine le scénario. Le tableau contient deux IDs, chaque objet déplacé entier.

### Equip — Fonction complète avec attente bornée

```vb
# Equip — Fonction complète avec attente bornée
#
# Équipe l’objet choisi sur la couche indiquée de votre personnage.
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

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.Equip(layer, item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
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

[ru](API-UO-Equip) · [en](API-UO-Equip-en) · [uk](API-UO-Equip-uk) · [de](API-UO-Equip-de) · [fr](API-UO-Equip-fr) · [it](API-UO-Equip-it) · [es](API-UO-Equip-es) · [zh-tw](API-UO-Equip-zh-tw) · [ja](API-UO-Equip-ja) · [ko](API-UO-Equip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
