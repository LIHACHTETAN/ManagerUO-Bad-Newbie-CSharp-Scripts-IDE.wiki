# UO.DressSavedSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Restaure l’ensemble enregistré par UO.SetDress() sans nom.

## Syntaxe exacte

```text
UO.DressSavedSet() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer Boolean réel : 1 = TRUE, toutes les demandes acceptées localement ou couches déjà identiques ; 0 = FALSE, ensemble absent, déconnexion ou refus. Any permet cet Integer. Ni ID, ni quantité, ni confirmation serveur.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- Vêtements : 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24 ; armes : 1 et 2. Cheveux, barbe, sac, monture et banque exclus.
- Enregistre les serials chargés actuellement portés par self. Même nom : remplacement. Une couche enregistrée vide sera vidée dans le vrai sac lors de la restauration ; un ensemble entièrement vide retire donc les objets de ses couches.
- L’ensemble appartient à l’état runtime. Aucun fichier créé ni transfert garanti vers un autre profil/runtime. La persistance de tout l’état client est distincte.
- Les IDs déjà corrects sont ignorés sans use/pickup. Aucun remplacement par type similaire. Un échec n’annule rien et les autres essais continuent. Connexion, objets chargés et vrai sac pour retirer requis.
- UO.Set("equipfordress", 0) : utilisation d’objet, mode initial ; non nul : pickup/equip. Les deux vérifient la couche portable. Aucun basculement des objets déjà portés. DressSpeed après acceptation, DropDelay en plus pour retirer.
- Dress/Arm renvoient Unit même en cas de refus. Le message d’acceptation ne confirme pas le serveur. Contrôler les couches avec attente bornée.
- [UO.SetDress](API-UO-SetDress-fr) · [UO.Dress](API-UO-Dress-fr) · [UO.DressSavedSet](API-UO-DressSavedSet-fr) · [UO.SetArm](API-UO-SetArm-fr) · [UO.Arm](API-UO-Arm-fr) · [UO.DressSpeed](API-UO-DressSpeed-fr)

### Fonctions internes : de l’appel au résultat

SetEquip lit GetEquips et mémorise un instantané. Equip compare les couches, appelle EquipSavedItem ou UnequipItem exact et cumule les refus. Envoyer ne confirme pas le serveur.

#### 1. Equip

Restaure l’ensemble enregistré par UO.SetDress() sans nom.

Integer Boolean réel : 1 = TRUE, toutes les demandes acceptées localement ou couches déjà identiques ; 0 = FALSE, ensemble absent, déconnexion ou refus. Any permet cet Integer. Ni ID, ni quantité, ni confirmation serveur.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0) : utilisation d’objet, mode initial ; non nul : pickup/equip. Les deux vérifient la couche portable. Aucun basculement des objets déjà portés. DressSpeed après acceptation, DropDelay en plus pour retirer.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `EquipSavedItem`.

#### 3. UnequipItem

Les IDs déjà corrects sont ignorés sans use/pickup. Aucun remplacement par type similaire. Un échec n’annule rien et les autres essais continuent. Connexion, objets chargés et vrai sac pour retirer requis.

Integer Boolean : 1 = TRUE, demande acceptée localement ; 0 = FALSE, refus. Ni confirmation serveur, ni ID, ni quantité. Le serveur peut refuser ensuite ; vérifier l’équipement réel après sa réponse.

Source du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UnequipItem`.




## Exemples

### Appel direct

```vb
# Appel direct
#
# Restaure l’ensemble enregistré par UO.SetDress() sans nom.
#
# Integer Boolean réel : 1 = TRUE, toutes les demandes acceptées localement ou couches déjà
# identiques ; 0 = FALSE, ensemble absent, déconnexion ou refus. Any permet cet Integer. Ni ID,
# ni quantité, ni confirmation serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # Enregistrer auparavant dans ce runtime. Enregistrer juste avant chaque restauration
    # remplacerait le but par les objets actuels.

    RETURN UO.DressSavedSet()
END SUB
```

**Explication des paramètres et du déroulement:**

- Enregistrer auparavant dans ce runtime. Enregistrer juste avant chaque restauration remplacerait le but par les objets actuels.

### Noms et mode de demande

```vb
# Noms et mode de demande
#
# Restaure l’ensemble enregistré par UO.SetDress() sans nom.
#
# Integer Boolean réel : 1 = TRUE, toutes les demandes acceptées localement ou couches déjà
# identiques ; 0 = FALSE, ensemble absent, déconnexion ou refus. Any permet cet Integer. Ni ID,
# ni quantité, ni confirmation serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # equipfordress non nul : pickup/equip ; 350 : DressSpeed en ms. Réglages conservés. Le serveur
    # décide.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.DressSavedSet()
END SUB
```

**Explication des paramètres et du déroulement:**

- equipfordress non nul : pickup/equip ; 350 : DressSpeed en ms. Réglages conservés. Le serveur décide.

### Fonction complète

```vb
# Fonction complète
#
# Restaure l’ensemble enregistré par UO.SetDress() sans nom.
#
# Integer Boolean réel : 1 = TRUE, toutes les demandes acceptées localement ou couches déjà
# identiques ; 0 = FALSE, ensemble absent, déconnexion ou refus. Any permet cet Integer. Ni ID,
# ni quantité, ni confirmation serveur.
#
# Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result =
# TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN.
# TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel
# peut répéter l’action ou lire un état modifié.

SUB Main()
    # lasttarget doit être une pièce du jeu sauvegardé. Couche 3 : chaussures ; 1 : main droite.
    # AwaitSlot vérifie au plus 20 fois, toutes les 100 ms, sans réémettre. Cela confirme cette
    # pièce seulement.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.DressSavedSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- lasttarget doit être une pièce du jeu sauvegardé. Couche 3 : chaussures ; 1 : main droite. AwaitSlot vérifie au plus 20 fois, toutes les 100 ms, sans réémettre. Cela confirme cette pièce seulement.

---

[ru](API-UO-DressSavedSet) · [en](API-UO-DressSavedSet-en) · [uk](API-UO-DressSavedSet-uk) · [de](API-UO-DressSavedSet-de) · [fr](API-UO-DressSavedSet-fr) · [it](API-UO-DressSavedSet-it) · [es](API-UO-DressSavedSet-es) · [zh-tw](API-UO-DressSavedSet-zh-tw) · [ja](API-UO-DressSavedSet-ja) · [ko](API-UO-DressSavedSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
