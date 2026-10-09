# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l’heure locale du PC sous forme HHMMSS pour choisir une plage horaire, pas pour mesurer une durée.

## Syntaxe exacte

```text
UO.Time() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer HHMMSS, 0..235959 avec minutes et secondes valides. 07:29:35 -> 72935 ; minuit -> 0. Zéro est une heure valide, pas une erreur ni un indicateur FALSE.

## Comportement

- Aucun paramètre ni forme avec arguments. Les parenthèses vides lisent seulement l’horloge : aucune attente, création de minuterie ou émission de paquet.
- RealTimeSource.Now lit DateTime.Now : date/heure locale du PC, pas UTC, heure du shard ou heure du jeu. Fuseau, heure d’été et modifications manuelles ont un effet. Chaque appel saisit son propre instant.
- Aucun zéro initial conservé, aucune milliseconde. 13:00:00 moins 12:59:59 donne numériquement 4041, pour une seule seconde réelle. À minuit la valeur revient à zéro.
- Ne soustrayez pas les codes calendaires pour mesurer un délai. Utilisez deux lectures Timer() d’une même exécution. L’horloge calendaire peut reculer.

### Fonctions internes : de l’appel au résultat

Étapes C# internes réelles. Les fonctions auxiliaires des exemples sont définies entièrement, ce ne sont pas des commandes supplémentaires du runtime.

#### 1. Time

Time lit timeSource.Now une fois puis calcule Hour * 10000 + Minute * 100 + Second.

Integer HHMMSS, 0..235959 avec minutes et secondes valides. 07:29:35 -> 72935 ; minuit -> 0. Zéro est une heure valide, pas une erreur ni un indicateur FALSE.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Time`.

RealTimeSource.Now lit DateTime.Now : date/heure locale du PC, pas UTC, heure du shard ou heure du jeu. Fuseau, heure d’été et modifications manuelles ont un effet. Chaque appel saisit son propre instant. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Aucun zéro initial conservé, aucune milliseconde. 13:00:00 moins 12:59:59 donne numériquement 4041, pour une seule seconde réelle. À minuit la valeur revient à zéro.


## Exemples

### Afficher séparément les champs horaires

```vb
# Afficher séparément les champs horaires
#
# Lit l’heure locale du PC sous forme HHMMSS pour choisir une plage horaire, pas pour mesurer
# une durée.
#
# Integer HHMMSS, 0..235959 avec minutes et secondes valides. 07:29:35 -> 72935 ; minuit -> 0.
# Zéro est une heure valide, pas une erreur ni un indicateur FALSE.

SUB Main()
    # stamp est lu une fois. Int(stamp/10000) donne les heures ; Int(stamp/100) MOD 100 les minutes
    # ; MOD 100 les secondes. Cet affichage simple ne complète pas les champs par des zéros.

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**Explication des paramètres et du déroulement:**

- stamp est lu une fois. Int(stamp/10000) donne les heures ; Int(stamp/100) MOD 100 les minutes ; MOD 100 les secondes. Cet affichage simple ne complète pas les champs par des zéros.

### Autoriser une série dans une plage du soir

```vb
# Autoriser une série dans une plage du soir
#
# Lit l’heure locale du PC sous forme HHMMSS pour choisir une plage horaire, pas pour mesurer
# une durée.
#
# Integer HHMMSS, 0..235959 avec minutes et secondes valides. 07:29:35 -> 72935 ; minuit -> 0.
# Zéro est une heure valide, pas une erreur ni un indicateur FALSE.

SUB Main()
    # 180000 signifie 18:00:00 inclus ; 220000 signifie 22:00:00 exclu. Une lecture décide si Main
    # continue. Aucun planning n’est enregistré, aucune série ne démarre automatiquement.

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- 180000 signifie 18:00:00 inclus ; 220000 signifie 22:00:00 exclu. Une lecture décide si Main continue. Aucun planning n’est enregistré, aucune série ne démarre automatiquement.

### Traiter une plage traversant minuit

```vb
# Traiter une plage traversant minuit
#
# Lit l’heure locale du PC sous forme HHMMSS pour choisir une plage horaire, pas pour mesurer
# une durée.
#
# Integer HHMMSS, 0..235959 avec minutes et secondes valides. 07:29:35 -> 72935 ; minuit -> 0.
# Zéro est une heure valide, pas une erreur ni un indicateur FALSE.

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) reçoit des HHMMSS valides. 230000..20000 signifie de 23:00
    # inclus à 02:00 exclu ; OR gère minuit. Des bornes égales désignent une plage vide. Main finit
    # pendant la période calme ; la fonction est entièrement fournie.

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- ClockInWindow(stamp,first,last) reçoit des HHMMSS valides. 230000..20000 signifie de 23:00 inclus à 02:00 exclu ; OR gère minuit. Des bornes égales désignent une plage vide. Main finit pendant la période calme ; la fonction est entièrement fournie.

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
