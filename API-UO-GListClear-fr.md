# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vide toute la liste temporaire avant une nouvelle série.

## Syntaxe exacte

```text
UO.GListClear() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit : aucune valeur ; Size vaut ensuite 0.

## Comportement

- La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.
- Un nouveau nom est ajouté à la fin. Réécrire un nom remplace sa valeur et sa casse au même endroit. Lire ne supprime rien. Ne pas vider ni ajouter pendant un parcours nécessitant des indices stables.
- Opérations locales sans paquets, recherche d’objets ni délai. Set/Get recherchent linéairement ; préférer Dictionary pour de grandes collections. Cette famille ne supprime pas une clé seule ; Clear supprime tout.

### Fonctions internes : de l’appel au résultat

Vide toute la liste temporaire avant une nouvelle série.

#### 1. GListClear

GListClear appelle Clear de la liste privée globalList.

Unit : aucune valeur ; Size vaut ensuite 0.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GListClear`.

La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.


## Exemples

### GListClear — 1

```vb
# GListClear — 1
#
# Vide toute la liste temporaire avant une nouvelle série.
#
# Unit : aucune valeur ; Size vaut ensuite 0.

SUB Main()
    # Clear retire les deux règles ; Size confirme la liste vide. Les objets restent intacts.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Clear retire les deux règles ; Size confirme la liste vide. Les objets restent intacts.

### GListClear — 2

```vb
# GListClear — 2
#
# Vide toute la liste temporaire avant une nouvelle série.
#
# Unit : aucune valeur ; Size vaut ensuite 0.

SUB Main()
    # Après effacement, seule ore avec graphic 0x19B9 est ajoutée.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- Après effacement, seule ore avec graphic 0x19B9 est ajoutée.

### GListClear — 3

```vb
# GListClear — 3
#
# Vide toute la liste temporaire avant une nouvelle série.
#
# Unit : aucune valeur ; Size vaut ensuite 0.

SUB Main()
    # Le nombre copié dans retained reste accessible ; la liste a maintenant 0 entrée.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le nombre copié dans retained reste accessible ; la liste a maintenant 0 entrée.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
