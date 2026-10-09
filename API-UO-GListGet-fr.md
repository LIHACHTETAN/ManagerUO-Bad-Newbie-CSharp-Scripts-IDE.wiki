# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit une règle ou un compteur temporaire par son nom.

## Syntaxe exacte

```text
UO.GListGet(nameValue:Any) -> Any
```

## Paramètres

- `nameValue` — Any est converti en texte. La casse est ignorée : bandage et BANDAGE sont une seule clé. Préférer un nom non vide ; un nom vide est accepté.

## Retour

Any : valeur enregistrée avec son type. Une clé absente donne Integer 0, indiscernable ici d’un zéro enregistré.

## Comportement

- La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.
- Un nouveau nom est ajouté à la fin. Réécrire un nom remplace sa valeur et sa casse au même endroit. Lire ne supprime rien. Ne pas vider ni ajouter pendant un parcours nécessitant des indices stables.
- Opérations locales sans paquets, recherche d’objets ni délai. Set/Get recherchent linéairement ; préférer Dictionary pour de grandes collections. Cette famille ne supprime pas une clé seule ; Clear supprime tout.

### Fonctions internes : de l’appel au résultat

Lit une règle ou un compteur temporaire par son nom.

#### 1. GListGet

GListGet : recherche du nom, puis Value ou InjectionValue.Zero.

Any : valeur enregistrée avec son type. Une clé absente donne Integer 0, indiscernable ici d’un zéro enregistré.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GListGet`.

La liste appartient à une instance du runtime. Les exécutions distinctes ont des listes distinctes. Ces commandes n’écrivent aucun fichier et ne font pas partie de l’état de profil sauvegardé ; un nouveau runtime commence vide. GList est distinct de VAR/Dim et UO.SetGlobal.


## Exemples

### GListGet — 1

```vb
# GListGet — 1
#
# Lit une règle ou un compteur temporaire par son nom.
#
# Any : valeur enregistrée avec son type. Une clé absente donne Integer 0, indiscernable ici
# d’un zéro enregistré.

SUB Main()
    # BANDAGE trouve bandage. 0x0E21 est le graphic du bandage, pas un serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- BANDAGE trouve bandage. 0x0E21 est le graphic du bandage, pas un serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Lit une règle ou un compteur temporaire par son nom.
#
# Any : valeur enregistrée avec son type. Une clé absente donne Integer 0, indiscernable ici
# d’un zéro enregistré.

SUB Main()
    # La fonction complète HasEntry parcourt les noms ASCII pour distinguer zéro enregistré et
    # absence.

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

- La fonction complète HasEntry parcourt les noms ASCII pour distinguer zéro enregistré et absence.

### GListGet — 3

```vb
# GListGet — 3
#
# Lit une règle ou un compteur temporaire par son nom.
#
# Any : valeur enregistrée avec son type. Une clé absente donne Integer 0, indiscernable ici
# d’un zéro enregistré.

SUB Main()
    # delay est en millisecondes. Le contrôle 50–5000 autorise ici WAIT(350).

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- delay est en millisecondes. Le contrôle 50–5000 autorise ici WAIT(350).

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
