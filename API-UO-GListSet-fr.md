# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Stocke une valeur nommée, telle une règle de butin ou un compteur, dans une liste temporaire.

## Syntaxe exacte

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Paramètres

- `nameValue` — Any est converti en texte. La casse est ignorée : bandage et BANDAGE sont une seule clé. Préférer un nom non vide ; un nom vide est accepté.
- `value` — Any conserve le type BASIC : Integer pour graphic/compteur, String pour un mode. Aucun objet du jeu n’est créé.

## Retour

Unit : aucune valeur de retour.

## Comportement

- La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.
- Un nouveau nom est ajouté à la fin. Réécrire un nom remplace sa valeur et sa casse au même endroit. Lire ne supprime rien. Ne pas vider ni ajouter pendant un parcours nécessitant des indices stables.
- Opérations locales sans paquets, recherche d’objets ni délai. Set/Get recherchent linéairement ; préférer Dictionary pour de grandes collections. Cette famille ne supprime pas une clé seule ; Clear supprime tout.

### Fonctions internes : de l’appel au résultat

Stocke une valeur nommée, telle une règle de butin ou un compteur, dans une liste temporaire.

#### 1. GListSet

GListSet : ToString du nom, FindIndex/OrdinalIgnoreCase, remplacement ou Add.

Unit : aucune valeur de retour.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GListSet`.

La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.


## Exemples

### GListSet — 1

```vb
# GListSet — 1
#
# Stocke une valeur nommée, telle une règle de butin ou un compteur, dans une liste temporaire.
#
# Unit : aucune valeur de retour.

SUB Main()
    # bandage/gold sont des règles avec des graphics. BANDAGE remplace la première sans troisième
    # entrée.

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

- bandage/gold sont des règles avec des graphics. BANDAGE remplace la première sans troisième entrée.

### GListSet — 2

```vb
# GListSet — 2
#
# Stocke une valeur nommée, telle une règle de butin ou un compteur, dans une liste temporaire.
#
# Unit : aucune valeur de retour.

SUB Main()
    # processed passe de 0 à 3 en trois étapes ; aucun objet n’est déplacé.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Explication des paramètres et du déroulement:**

- processed passe de 0 à 3 en trois étapes ; aucun objet n’est déplacé.

### GListSet — 3

```vb
# GListSet — 3
#
# Stocke une valeur nommée, telle une règle de butin ou un compteur, dans une liste temporaire.
#
# Unit : aucune valeur de retour.

SUB Main()
    # mode est une chaîne, limit vaut 2. La condition choisit deux étapes bornées.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- mode est une chaîne, limit vaut 2. La condition choisit deux étapes bornées.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
