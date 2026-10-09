# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Écrit un réglage nommé pour UO.GetGlobal. Réécrire la même clé remplace sa valeur.

## Syntaxe exacte

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Paramètres

- `name` — Nom de la forme courte. La casse compte : "Loot" et "loot" sont deux clés différentes. Ce n’est pas un chemin de fichier.
- `GlobalRegion` — GlobalRegion est une étiquette de région libre, VarName sa clé. Les deux deviennent du texte et sont comparés sans tenir compte de la casse. 0 et 1 sont admis mais ne créent AUCUN partage entre profils ni stockage serveur. Ne mettez pas le séparateur U+001F dans ces noms.
- `VarName` — GlobalRegion est une étiquette de région libre, VarName sa clé. Les deux deviennent du texte et sont comparés sans tenir compte de la casse. 0 et 1 sont admis mais ne créent AUCUN partage entre profils ni stockage serveur. Ne mettez pas le séparateur U+001F dans ces noms.
- `value` — Valeur à écrire. La forme courte accepte String, Integer ou Decimal mais stocke du texte. Ses surcharges numériques utilisent la culture .NET courante ; passez CStr(number) pour un texte numérique portable. VarValue de la forme régionale est également converti en texte.
- `VarValue` — Valeur à écrire. La forme courte accepte String, Integer ou Decimal mais stocke du texte. Ses surcharges numériques utilisent la culture .NET courante ; passez CStr(number) pour un texte numérique portable. VarValue de la forme régionale est également converti en texte.

## Retour

Unit — aucun résultat. Appelez sur une ligne séparée, sans affectation du résultat ni comparaison à TRUE.

## Comportement

- Les formes courte et régionale utilisent deux stockages indépendants dans l’état du runtime courant. SetGlobal("x", value) n’écrit pas dans GetGlobal(0, "x"). Les instantanés contiennent les deux, mais cet appel n’écrit pas de fichier : la persistance du profil s’en charge. Les autres profils ne reçoivent pas ces valeurs automatiquement. VAR/Dim globaux et GList sont distincts.
- Une valeur enregistrée "N/A" (forme courte) ou "" (forme régionale) ne se distingue pas d’une absence avec GetGlobal seul. Évitez ces marqueurs comme données ou ajoutez une clé de présence. Vérifiez le texte avant conversion numérique.
- Valeur à écrire. La forme courte accepte String, Integer ou Decimal mais stocke du texte. Ses surcharges numériques utilisent la culture .NET courante ; passez CStr(number) pour un texte numérique portable. VarValue de la forme régionale est également converti en texte.
- [UO.GetGlobal](API-UO-GetGlobal-fr) · [UO.SetGlobal](API-UO-SetGlobal-fr) · [UO.GListGet](API-UO-GListGet-fr)
- Dans le host client normal, ces données viennent de GetPersistentState du manager et sont partagées entre scripts/chat/macros du même monde/profil, pas privées à un script. Un autre processus ou un InjectionRuntimeState explicitement indépendant a un autre état. Le chargement/nettoyage du profil peut le remplacer ; les serial enregistrés doivent être vérifiés dans le monde chargé.

### Fonctions internes : de l’appel au résultat

Écrit un réglage nommé pour UO.GetGlobal. Réécrire la même clé remplace sa valeur.

#### 1. SetGlobal

name, value

Globals verrouille son dictionnaire. SetGlobal convertit les nombres en texte et écrit la clé exacte ; GetGlobal la recherche et renvoie "N/A" si elle manque.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; fonction `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility convertit les arguments avec Text puis joint région et nom par U+001F. GlobalVariables ignore la casse. Une écriture remplace la valeur ; une lecture absente donne une chaîne vide.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copie les deux dictionnaires dans un instantané. Restore appelle Globals.Replace pour les noms courts et remplace GlobalVariables pour les régions. Les casses distinctes des noms courts sont conservées ; ce code n’écrit pas lui-même de fichier.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; fonction `Capture`.

Une valeur enregistrée "N/A" (forme courte) ou "" (forme régionale) ne se distingue pas d’une absence avec GetGlobal seul. Évitez ces marqueurs comme données ou ajoutez une clé de présence. Vérifiez le texte avant conversion numérique.


## Exemples

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Écrit un réglage nommé pour UO.GetGlobal. Réécrire la même clé remplace sa valeur.
#
# Unit — aucun résultat. Appelez sur une ligne séparée, sans affectation du résultat ni
# comparaison à TRUE.

SUB Main()
    # Délai : manual.delay est le nom ; 350/600 sont des millisecondes. IsNumeric vérifie avant Val.
    # WAIT suspend uniquement ce script, sans modifier le débit réseau.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Délai : manual.delay est le nom ; 350/600 sont des millisecondes. IsNumeric vérifie avant Val. WAIT suspend uniquement ce script, sans modifier le débit réseau.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Écrit un réglage nommé pour UO.GetGlobal. Réécrire la même clé remplace sa valeur.
#
# Unit — aucun résultat. Appelez sur une ligne séparée, sans affectation du résultat ni
# comparaison à TRUE.

SUB Main()
    # Mode : manual et gather sont des régions distinctes, mode est la clé. MANUAL/MODE retrouve
    # manual/mode. Seul hide demande Hiding ; SetGlobal ne produit aucune action de jeu.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Mode : manual et gather sont des régions distinctes, mode est la clé. MANUAL/MODE retrouve manual/mode. Seul hide demande Hiding ; SetGlobal ne produit aucune action de jeu.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Écrit un réglage nommé pour UO.GetGlobal. Réécrire la même clé remplace sa valeur.
#
# Unit — aucun résultat. Appelez sur une ligne séparée, sans affectation du résultat ni
# comparaison à TRUE.

SUB Main()
    # ReadDelay(name, fallback) est fournie intégralement : 350 ms par défaut si la valeur manque,
    # n’est pas numérique ou sort de 50–5000. La boucle attend trois fois, sans répétition infinie.

    UO.SetGlobal("manual.delay", "invalid")
    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ReadDelay(name, fallback) est fournie intégralement : 350 ms par défaut si la valeur manque, n’est pas numérique ou sort de 50–5000. La boucle attend trois fois, sans répétition infinie.

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
