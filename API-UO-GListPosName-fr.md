# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom d’une entrée à sa position.

## Syntaxe exacte

```text
UO.GListPosName(index:Integer) -> String
```

## Paramètres

- `index` — Integer de 0 à GListSize()-1 ; ni serial, ni graphic, ni quantité de pile.

## Retour

String : nom avec la dernière casse enregistrée. Index invalide ou clé vide : "".

## Comportement

- La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.
- Un nouveau nom est ajouté à la fin. Réécrire un nom remplace sa valeur et sa casse au même endroit. Lire ne supprime rien. Ne pas vider ni ajouter pendant un parcours nécessitant des indices stables.
- Opérations locales sans paquets, recherche d’objets ni délai. Set/Get recherchent linéairement ; préférer Dictionary pour de grandes collections. Cette famille ne supprime pas une clé seule ; Clear supprime tout.

### Fonctions internes : de l’appel au résultat

Lit le nom d’une entrée à sa position.

#### 1. GListPosName

GListPosName vérifie 0 <= index < Count : Key, sinon String.Empty.

String : nom avec la dernière casse enregistrée. Index invalide ou clé vide : "".

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GListPosName`.

La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.


## Exemples

### GListPosName — 1

```vb
# GListPosName — 1
#
# Lit le nom d’une entrée à sa position.
#
# String : nom avec la dernière casse enregistrée. Index invalide ou clé vide : "".

SUB Main()
    # L’indice 0 désigne la première règle ; on vérifie d’abord la présence d’entrées.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’indice 0 désigne la première règle ; on vérifie d’abord la présence d’entrées.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Lit le nom d’une entrée à sa position.
#
# String : nom avec la dernière casse enregistrée. Index invalide ou clé vide : "".

SUB Main()
    # HasEntry donne TRUE pour le compteur nul enregistré et FALSE pour le nom absent.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- HasEntry donne TRUE pour le compteur nul enregistré et FALSE pour le nom absent.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Lit le nom d’une entrée à sa position.
#
# String : nom avec la dernière casse enregistrée. Index invalide ou clé vide : "".

SUB Main()
    # La première casse devient BANDAGE ; gold reste deuxième.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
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

- La première casse devient BANDAGE ; gold reste deuxième.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
