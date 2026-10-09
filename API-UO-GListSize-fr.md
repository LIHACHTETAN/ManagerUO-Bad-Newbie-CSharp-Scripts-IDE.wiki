# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Compte les entrées pour détecter une liste vide ou borner son parcours.

## Syntaxe exacte

```text
UO.GListSize() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer >= 0 : nombre de noms uniques, pas d’objets ni d’unités empilées.

## Comportement

- La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.
- Un nouveau nom est ajouté à la fin. Réécrire un nom remplace sa valeur et sa casse au même endroit. Lire ne supprime rien. Ne pas vider ni ajouter pendant un parcours nécessitant des indices stables.
- Opérations locales sans paquets, recherche d’objets ni délai. Set/Get recherchent linéairement ; préférer Dictionary pour de grandes collections. Cette famille ne supprime pas une clé seule ; Clear supprime tout.

### Fonctions internes : de l’appel au résultat

Compte les entrées pour détecter une liste vide ou borner son parcours.

#### 1. GListSize

GListSize lit Count de globalList.

Integer >= 0 : nombre de noms uniques, pas d’objets ni d’unités empilées.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GListSize`.

La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.


## Exemples

### GListSize — 1

```vb
# GListSize — 1
#
# Compte les entrées pour détecter une liste vide ou borner son parcours.
#
# Integer >= 0 : nombre de noms uniques, pas d’objets ni d’unités empilées.

SUB Main()
    # Une liste vide quitte la procédure avant traitement.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Une liste vide quitte la procédure avant traitement.

### GListSize — 2

```vb
# GListSize — 2
#
# Compte les entrées pour détecter une liste vide ou borner son parcours.
#
# Integer >= 0 : nombre de noms uniques, pas d’objets ni d’unités empilées.

SUB Main()
    # Les indices 0 et 1 sont valides ; i < Size exclut 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- Les indices 0 et 1 sont valides ; i < Size exclut 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Compte les entrées pour détecter une liste vide ou borner son parcours.
#
# Integer >= 0 : nombre de noms uniques, pas d’objets ni d’unités empilées.

SUB Main()
    # Remplacer BANDAGE laisse Size à 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Remplacer BANDAGE laisse Size à 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
