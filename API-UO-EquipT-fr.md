# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche l'élément du graphic/type spécifié dans le sac à dos et essaie de le placer sur le calque de personnage spécifié. Par exemple, il vous permet d'équiper un poignard sans serial enregistré. L'équipe ne sélectionne pas le corps du personnage : les 0x0190/0x0191 ne sont pas des exemples d'armes appropriés ici.

## Noms et numéros des calques

| Numéro | Noms de chaînes valides |
| --- : | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

Un nom reconnaissable ne rend pas la couche adaptée au port d’un article. Invalid (0) est rejeté ; Les couches de chargeur, de banque, de cheveux et de monture ne sont pas des emplacements d'armes ordinaires. Pour équiper l'article, il doit disposer des données appropriées wearable/layer.

## Syntaxe exacte

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## Paramètres

- `layer` — Couche d'équipement. Ligne "Rhand" - main droite (1), "Lhand" - main gauche (2) ; un nombre numérique est également acceptable. Tous les noms reconnus sont répertoriés dans le tableau des couches. La chaîne "1" ne remplace pas le numéro 1 : un nom de chaîne inconnu provoque une erreur. Sélectionnez la couche réelle de l'objet lui-même : la commande ne modifie pas son emplacement valide.
- `type` — Un objet graphic, par exemple 0x0F51 - un poignard. Ce n'est pas serial d'une chose spécifique ni graphic du corps mobile. Nombre ou chaîne numérique hex. La couleur n'est pas spécifiée : tout hue est recherché ; la recherche inclut de manière récursive les sous-conteneurs chargés du sac à dos. Les recherches -1/0xFFFF comme wildcard ici sont pratiquement inutiles pour choisir les armes : la première chose qui ne correspond peut-être pas à la couche sera prise.

## Retour

Le résultat dépend des types d'arguments. Deux Integer exacts (par exemple 1, 0x0F51) sélectionnent le formulaire Equipt et renvoient Integer 1/TRUE si le client a accepté l'action d'équipement, sinon 0/FALSE. La chaîne layer ou type utilise la forme générale EquipT avec le résultat Unit : aucune valeur, ne pas affecter l'appel à une variable. La casse des lettres de la commande ne change pas la forme. Aucun formulaire n'attend la confirmation du serveur ; Vous pouvez vérifier l'article que vous portez déjà via ObjAtLayer et GetType.

## Comportement

- Les deux arguments sont requis. Tout d'abord, FindType recherche un article dans le sac à dos, puis Equip vérifie son adéquation. La recherche met à jour les résultats globaux FindItem/FindCount/GetFoundItems. S'il existe plusieurs correspondances, le premier élément adapté à la recherche est sélectionné ; il n'y a pas de choix séparé par qualité, hue ou nom.
- Le client vérifie le drapeau wearable, la couche réelle de l'objet (1..29) et la possibilité de le lever. L'élément doit être chargé. Le serveur décide en outre si son port est autorisé ; une demande locale acceptée ne prouve pas le succès.
- S'il n'y a aucune rubrique, le formulaire Unit affiche le message No item found ; la forme numérique renvoie 0. Si vous devez sélectionner un élément spécifique par couleur/serial, utilisez FindType et Equip distincts. [UO.Equip](API-UO-Equip-fr) accepte ID de l'élément trouvé.
- En attendant une réponse, ne démarrez pas en même temps un autre transfert d’article. Vérifiez les changements de calque plutôt que de répéter l'action à l'infini.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. EquipT

Le formulaire général convertit type, le recherche en backpack et convertit le nom/numéro en layer.

L'appel se termine par Unit ; le résultat bridge.Equip n'est pas transmis au script.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

Le formulaire Integer/Integer effectue la même recherche et renvoie le résultat bridge.Equip.

Aucun article - 0 ; Le serial trouvé n'est pas lui-même le résultat de cette commande.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

Vérifie wearable, couche d'articles, puis récupère et envoie l'équipement.

1 signifie une action locale acceptée, et non une réponse confirmée du serveur.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

Vous trouverez ci-dessous la fonction personnalisée complète avec une attente limitée. Il s'agit d'un exemple de script, pas d'une commande intégrée distincte.


## Exemples

### Équiper le poignard par nom de chaîne de couche

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - couche 1. 0x0F51 - Dague graphic dans le sac à dos.
        # La forme chaîne renvoie Unit: call sur une ligne distincte.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La ligne Rhand sélectionne le calque de droite. Le poignard doit être accessible dans un sac à dos chargé. N'importe quelle couleur ; le nombre d'arguments est toujours de deux.

### Gérer l'échec du formulaire de numéro

```vb
SUB Main()
    # Les deux arguments Integer : le résultat 1/0 est disponible.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # Le serveur peut envoyer une confirmation ultérieurement.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 1 - couche, 0x0F51 - type. FALSE est équivalent à 0 pour la forme numérique du résultat uniquement. 300 ms - courte attente pour un exemple ; l'absence de chose après cela ne prouve pas une panne définitive du serveur.

### Fonction complète : enfilez et attendez le type souhaité.

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 définit l'attente maximale en millisecondes. La vérification de chaque ms 50 n'envoie pas de rééquipement. TRUE de cette fonction personnalisée signifie que le client voit déjà le type souhaité sur le calque ; il s'agit d'un contrôle plus fort que le retour de Equipt en acceptant la demande.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- timeoutMs=2000 définit l'attente maximale en millisecondes. La vérification de chaque ms 50 n'envoie pas de rééquipement. TRUE de cette fonction personnalisée signifie que le client voit déjà le type souhaité sur le calque ; il s'agit d'un contrôle plus fort que le retour de Equipt en acceptant la demande.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
