# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie si le curseur du client est occupé par un élément ramassé.

## Syntaxe exacte

```text
UO.Picking() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 — ItemHold.Enabled installé ; 0 - non installé. Il s'agit d'un état client, et non d'une confirmation de livraison ID ou serveur. Un objet capté par une souris ou autre script est pris en compte.

Résultat logique : 1 = TRUE, 0 = FALSE. Après VAR result = commande(...), utilisez IF result = TRUE THEN ou IF result = 1 THEN ; sinon IF result = FALSE THEN ou IF result = 0 THEN. TRUE/FALSE sans guillemets. Appelez une seule fois et conservez le résultat : un nouvel appel peut répéter l’action ou lire un état modifié.

## Comportement

- La lecture ne ramasse ni ne laisse tomber un objet.
- Pour votre propre transfert, vérifiez également le résultat Drag/DragItem ; le curseur occupé de quelqu'un d'autre ne signifie pas que l'élément souhaité a été récupéré avec succès.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Picking

Vérifie si le curseur du client est occupé par un élément ramassé.

Formulaires enregistrés :
```text
UO.Picking() -> Integer
```

La lecture ne ramasse ni ne laisse tomber un objet.

Fragment testé C# :
```csharp
public int Picking() => bridge.Picking();
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Picking`.

#### 2. Picking

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Pour votre propre transfert, vérifiez également le résultat Drag/DragItem ; le curseur occupé de quelqu'un d'autre ne signifie pas que l'élément souhaité a été récupéré avec succès.

Fragment testé C# :
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Picking`.

Integer 1 — ItemHold.Enabled installé ; 0 - non installé. Il s'agit d'un état client, et non d'une confirmation de livraison ID ou serveur. Un objet capté par une souris ou autre script est pris en compte.


## Exemples

### Afficher l'état

```vb
# Afficher l'état
#
# Vérifie si le curseur du client est occupé par un élément ramassé.
#
# Integer 1 — ItemHold.Enabled installé ; 0 - non installé. Il s'agit de l'état du client, pas de ID et non
# confirmation de livraison du serveur. Un objet capté par une souris ou autre script est pris en compte.

SUB Main()
    # Il n'y a pas d'arguments.
    # Sorties 1 ou 0.

    UO.Print(STR(UO.Picking()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n'y a pas d'arguments.
- Sorties 1 ou 0.

### Vérifiez les mains occupées avant de saisir

```vb
# Vérifiez les mains occupées avant de saisir
#
# Vérifie si le curseur du client est occupé par un élément ramassé.
#
# Integer 1 — ItemHold.Enabled installé ; 0 - non installé. Il s'agit de l'état du client, pas de ID et non
# confirmation de livraison du serveur. Un objet capté par une souris ou autre script est pris en compte.

SUB Main()
    # Un argument Drag signifie la pile entière et timeout=0.
    # Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Un argument Drag signifie la pile entière et timeout=0.
- Picking vérifie le curseur partagé du client. N'exécutez pas deux migrations indépendantes en même temps.

### Attendez le curseur libre avec limite

```vb
# Attendez le curseur libre avec limite
#
# Vérifie si le curseur du client est occupé par un élément ramassé.
#
# Integer 1 — ItemHold.Enabled installé ; 0 - non installé. Il s'agit de l'état du client, pas de ID et non
# confirmation de livraison du serveur. Un objet capté par une souris ou autre script est pris en compte.

SUB Main()
    # Le contrôle est répété jusqu'à vingt fois avec des pauses de 50 ms.
    # La commande ne libère pas le curseur et n'annule pas le mouvement de quelqu'un d'autre.

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Le contrôle est répété jusqu'à vingt fois avec des pauses de 50 ms.
- La commande ne libère pas le curseur et n'annule pas le mouvement de quelqu'un d'autre.

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
