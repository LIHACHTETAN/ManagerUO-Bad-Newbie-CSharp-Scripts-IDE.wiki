# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit un réglage nommé du script, par exemple un délai ou un mode. Ce stockage API est distinct des variables BASIC.

## Syntaxe exacte

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Paramètres

- `name` — Nom de la forme courte. La casse compte : "Loot" et "loot" sont deux clés différentes. Ce n’est pas un chemin de fichier.
- `GlobalRegion` — GlobalRegion est une étiquette de région libre, VarName sa clé. Les deux deviennent du texte et sont comparés sans tenir compte de la casse. 0 et 1 sont admis mais ne créent AUCUN partage entre profils ni stockage serveur. Ne mettez pas le séparateur U+001F dans ces noms.
- `VarName` — GlobalRegion est une étiquette de région libre, VarName sa clé. Les deux deviennent du texte et sont comparés sans tenir compte de la casse. 0 et 1 sont admis mais ne créent AUCUN partage entre profils ni stockage serveur. Ne mettez pas le séparateur U+001F dans ces noms.

## Retour

Toujours String : GetGlobal(name) renvoie le texte ou "N/A" si la clé manque. GetGlobal(GlobalRegion, VarName) renvoie réellement du texte ou "", malgré son enregistrement Any. Ce n’est ni un Boolean ni un nombre automatiquement restauré.

## Comportement

- Les formes courte et régionale utilisent deux stockages indépendants dans l’état du runtime courant. SetGlobal("x", value) n’écrit pas dans GetGlobal(0, "x"). Les instantanés contiennent les deux, mais cet appel n’écrit pas de fichier : la persistance du profil s’en charge. Les autres profils ne reçoivent pas ces valeurs automatiquement. VAR/Dim globaux et GList sont distincts.
- Une valeur enregistrée "N/A" (forme courte) ou "" (forme régionale) ne se distingue pas d’une absence avec GetGlobal seul. Évitez ces marqueurs comme données ou ajoutez une clé de présence. Vérifiez le texte avant conversion numérique.
- Valeur à écrire. La forme courte accepte String, Integer ou Decimal mais stocke du texte. Ses surcharges numériques utilisent la culture .NET courante ; passez CStr(number) pour un texte numérique portable. VarValue de la forme régionale est également converti en texte.
- [UO.GetGlobal](API-UO-GetGlobal-fr) · [UO.SetGlobal](API-UO-SetGlobal-fr) · [UO.GListGet](API-UO-GListGet-fr)

### Fonctions internes : de l’appel au résultat

Lit un réglage nommé du script, par exemple un délai ou un mode. Ce stockage API est distinct des variables BASIC.

#### 1. GetGlobal

name

Globals verrouille son dictionnaire. SetGlobal convertit les nombres en texte et écrit la clé exacte ; GetGlobal la recherche et renvoie "N/A" si elle manque.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; fonction `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility convertit les arguments avec Text puis joint région et nom par U+001F. GlobalVariables ignore la casse. Une écriture remplace la valeur ; une lecture absente donne une chaîne vide.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copie les deux dictionnaires dans un instantané. Restore appelle Globals.Replace pour les noms courts et remplace GlobalVariables pour les régions. Les casses distinctes des noms courts sont conservées ; ce code n’écrit pas lui-même de fichier.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; fonction `Capture`.

Une valeur enregistrée "N/A" (forme courte) ou "" (forme régionale) ne se distingue pas d’une absence avec GetGlobal seul. Évitez ces marqueurs comme données ou ajoutez une clé de présence. Vérifiez le texte avant conversion numérique.


## Exemples

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Lit un réglage nommé du script, par exemple un délai ou un mode. Ce stockage API est distinct
# des variables BASIC.
#
# Toujours String : GetGlobal(name) renvoie le texte ou "N/A" si la clé manque.
# GetGlobal(GlobalRegion, VarName) renvoie réellement du texte ou "", malgré son enregistrement
# Any. Ce n’est ni un Boolean ni un nombre automatiquement restauré.

SUB Main()
    # Délai : manual.delay est le nom ; 350/600 sont des millisecondes. IsNumeric vérifie avant Val.
    # WAIT suspend uniquement ce script, sans modifier le débit réseau.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**Explication des paramètres et du déroulement:**

- Délai : manual.delay est le nom ; 350/600 sont des millisecondes. IsNumeric vérifie avant Val. WAIT suspend uniquement ce script, sans modifier le débit réseau.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Lit un réglage nommé du script, par exemple un délai ou un mode. Ce stockage API est distinct
# des variables BASIC.
#
# Toujours String : GetGlobal(name) renvoie le texte ou "N/A" si la clé manque.
# GetGlobal(GlobalRegion, VarName) renvoie réellement du texte ou "", malgré son enregistrement
# Any. Ce n’est ni un Boolean ni un nombre automatiquement restauré.

SUB Main()
    # Mode : manual et gather sont des régions distinctes, mode est la clé. MANUAL/MODE retrouve
    # manual/mode. Seul hide demande Hiding ; SetGlobal ne produit aucune action de jeu.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Mode : manual et gather sont des régions distinctes, mode est la clé. MANUAL/MODE retrouve manual/mode. Seul hide demande Hiding ; SetGlobal ne produit aucune action de jeu.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Lit un réglage nommé du script, par exemple un délai ou un mode. Ce stockage API est distinct
# des variables BASIC.
#
# Toujours String : GetGlobal(name) renvoie le texte ou "N/A" si la clé manque.
# GetGlobal(GlobalRegion, VarName) renvoie réellement du texte ou "", malgré son enregistrement
# Any. Ce n’est ni un Boolean ni un nombre automatiquement restauré.

SUB Main()
    # ReadDelay(name, fallback) est fournie intégralement : 350 ms par défaut si la valeur manque,
    # n’est pas numérique ou sort de 50–5000. La boucle attend trois fois, sans répétition infinie.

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

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
