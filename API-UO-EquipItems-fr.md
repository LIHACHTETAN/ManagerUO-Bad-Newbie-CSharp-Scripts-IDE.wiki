# UO.EquipItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Équipe un objet ou un tableau d’objets. La couche provient des données portables du tile, donc un objet dans le sac peut être équipé.

## Syntaxe exacte

```text
UO.EquipItems(Items:Any) -> Any
```

## Paramètres

- `Items` — ID obligatoire ou tableau d’IDs. Éléments entiers ou chaînes hexadécimales numériques. Un argument unique accepte aussi "lasttarget"/un nom AddObject. DIM items[1] crée deux éléments, indices 0 et 1. Ni couches ni types.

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

#### 1. ChangeEquipmentItems

Pour un tableau, 1 signifie que toutes les opérations sont acceptées. Un refus donne 0 ; les éléments suivants sont traités sans annulation des précédents. Tableau vide : 1 sans action. Disarm/Undress donnent aussi 1 si les couches sont déjà vides ; échec partiel : 0.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ChangeEquipmentItems`.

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

### EquipItems — Un objet ou une couche

```vb
# EquipItems — Un objet ou une couche
#
# Équipe un objet ou un tableau d’objets. La couche provient des données portables du tile, donc
# un objet dans le sac peut être équipé.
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
    RETURN UO.EquipItems(item)
END SUB
```

**Explication des paramètres et du déroulement:**

- Sélectionner d’abord un objet adapté : lasttarget donne son ID. La couche 1 d’Equip/WearItem exige une arme de main droite. Unequip(1) vide cette main ; Disarm/Undress ont des couches fixes. Pas de répétition automatique après refus.

### EquipItems — Deux objets et IDs conservés

```vb
# EquipItems — Deux objets et IDs conservés
#
# Équipe un objet ou un tableau d’objets. La couche provient des données portables du tile, donc
# un objet dans le sac peut être équipé.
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
    DIM items[1]
    items[0] = first
    items[1] = second
    RETURN UO.EquipItems(items)
END SUB
```

**Explication des paramètres et du déroulement:**

- 0x0F5E est un exemple d’épée, 0x1B76 de bouclier. FindType cherche dans le sac chargé ; ASC convertit l’ID hexadécimal. Le retrait lit vos couches actuelles. L’absence d’un objet requis termine le scénario. Le tableau contient deux IDs, chaque objet déplacé entier.

### EquipItems — Fonction complète avec attente bornée

```vb
# EquipItems — Fonction complète avec attente bornée
#
# Équipe un objet ou un tableau d’objets. La couche provient des données portables du tile, donc
# un objet dans le sac peut être équipé.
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
    IF NOT UO.EquipItems(item) THEN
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

[ru](API-UO-EquipItems) · [en](API-UO-EquipItems-en) · [uk](API-UO-EquipItems-uk) · [de](API-UO-EquipItems-de) · [fr](API-UO-EquipItems-fr) · [it](API-UO-EquipItems-it) · [es](API-UO-EquipItems-es) · [zh-tw](API-UO-EquipItems-zh-tw) · [ja](API-UO-EquipItems-ja) · [ko](API-UO-EquipItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
