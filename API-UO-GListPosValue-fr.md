# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit une valeur à sa position, par exemple un graphic enregistré.

## Syntaxe exacte

```text
UO.GListPosValue(index:Integer) -> Any
```

## Paramètres

- `index` — Integer de 0 à GListSize()-1 ; ni serial, ni graphic, ni quantité de pile.

## Retour

Any : valeur typée ; index invalide : Integer 0. Un vrai zéro reste valide.

## Comportement

- La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.
- Un nouveau nom est ajouté à la fin. Réécrire un nom remplace sa valeur et sa casse au même endroit. Lire ne supprime rien. Ne pas vider ni ajouter pendant un parcours nécessitant des indices stables.
- Opérations locales sans paquets, recherche d’objets ni délai. Set/Get recherchent linéairement ; préférer Dictionary pour de grandes collections. Cette famille ne supprime pas une clé seule ; Clear supprime tout.

### Fonctions internes : de l’appel au résultat

Lit une valeur à sa position, par exemple un graphic enregistré.

#### 1. GListPosValue

GListPosValue vérifie les mêmes limites : Value, sinon InjectionValue.Zero.

Any : valeur typée ; index invalide : Integer 0. Un vrai zéro reste valide.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GListPosValue`.

La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.


## Exemples

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Lit une valeur à sa position, par exemple un graphic enregistré.
#
# Any : valeur typée ; index invalide : Integer 0. Un vrai zéro reste valide.

SUB Main()
    # L’indice 1 choisit gold, deuxième règle ; les limites sont vérifiées avant lecture.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’indice 1 choisit gold, deuxième règle ; les limites sont vérifiées avant lecture.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Lit une valeur à sa position, par exemple un graphic enregistré.
#
# Any : valeur typée ; index invalide : Integer 0. Un vrai zéro reste valide.

SUB Main()
    # La boucle cherche dans les règles, pas dans le monde ; aucune requête de jeu.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- La boucle cherche dans les règles, pas dans le monde ; aucune requête de jeu.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Lit une valeur à sa position, par exemple un graphic enregistré.
#
# Any : valeur typée ; index invalide : Integer 0. Un vrai zéro reste valide.

SUB Main()
    # L’indice 0 existe : zéro est un compteur valide, pas une preuve d’absence.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- L’indice 0 existe : zéro est un compteur valide, pas une preuve d’absence.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
