# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la date locale du PC sous forme YYMMDD pour nommer une série quotidienne ou détecter un changement de date.

## Syntaxe exacte

```text
UO.Date() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer YYMMDD : 2026-09-30 -> 260930. Sans séparateurs ni conservation des zéros initiaux. Ni durée, ni horodatage Unix, ni TRUE/FALSE.

## Comportement

- Aucun paramètre ni forme avec arguments. Les parenthèses vides lisent seulement l’horloge : aucune attente, création de minuterie ou émission de paquet.
- RealTimeSource.Now lit DateTime.Now : date/heure locale du PC, pas UTC, heure du shard ou heure du jeu. Fuseau, heure d’été et modifications manuelles ont un effet. Chaque appel saisit son propre instant.
- Seuls les deux derniers chiffres de l’année restent : 2000-01-01 et 2100-01-01 donnent 101. Les siècles sont indistinguables. Des appels Date et Time séparés peuvent encadrer minuit.
- Ne soustrayez pas les codes calendaires pour mesurer un délai. Utilisez deux lectures Timer() d’une même exécution. L’horloge calendaire peut reculer.

### Fonctions internes : de l’appel au résultat

Étapes C# internes réelles. Les fonctions auxiliaires des exemples sont définies entièrement, ce ne sont pas des commandes supplémentaires du runtime.

#### 1. Date

Date lit timeSource.Now une fois puis calcule (Year % 100) * 10000 + Month * 100 + Day.

Integer YYMMDD : 2026-09-30 -> 260930. Sans séparateurs ni conservation des zéros initiaux. Ni durée, ni horodatage Unix, ni TRUE/FALSE.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Date`.

RealTimeSource.Now lit DateTime.Now : date/heure locale du PC, pas UTC, heure du shard ou heure du jeu. Fuseau, heure d’été et modifications manuelles ont un effet. Chaque appel saisit son propre instant. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Seuls les deux derniers chiffres de l’année restent : 2000-01-01 et 2100-01-01 donnent 101. Les siècles sont indistinguables. Des appels Date et Time séparés peuvent encadrer minuit.


## Exemples

### Nommer une série quotidienne de récolte

```vb
# Nommer une série quotidienne de récolte
#
# Lit la date locale du PC sous forme YYMMDD pour nommer une série quotidienne ou détecter un
# changement de date.
#
# Integer YYMMDD : 2026-09-30 -> 260930. Sans séparateurs ni conservation des zéros initiaux. Ni
# durée, ni horodatage Unix, ni TRUE/FALSE.

SUB Main()
    # L’appel sans paramètres est conservé une fois ; sessionLabel est une chaîne comme
    # harvest-260930. Print affiche seulement ce nom, sans créer de fichier ni récolter.

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**Explication des paramètres et du déroulement:**

- L’appel sans paramètres est conservé une fois ; sessionLabel est une chaîne comme harvest-260930. Print affiche seulement ce nom, sans créer de fichier ni récolter.

### Terminer une série au changement de jour local

```vb
# Terminer une série au changement de jour local
#
# Lit la date locale du PC sous forme YYMMDD pour nommer une série quotidienne ou détecter un
# changement de date.
#
# Integer YYMMDD : 2026-09-30 -> 260930. Sans séparateurs ni conservation des zéros initiaux. Ni
# durée, ni horodatage Unix, ni TRUE/FALSE.

SUB Main()
    # originalDate conserve la date initiale. Timer limite l’observation à 60 secondes ; WAIT(1000)
    # vérifie environ chaque seconde. Un changement termine Main, sans attendre minuit indéfiniment
    # ni affirmer que le jour serveur a changé.

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**Explication des paramètres et du déroulement:**

- originalDate conserve la date initiale. Timer limite l’observation à 60 secondes ; WAIT(1000) vérifie environ chaque seconde. Un changement termine Main, sans attendre minuit indéfiniment ni affirmer que le jour serveur a changé.

### Extraire année, mois et jour

```vb
# Extraire année, mois et jour
#
# Lit la date locale du PC sous forme YYMMDD pour nommer une série quotidienne ou détecter un
# changement de date.
#
# Integer YYMMDD : 2026-09-30 -> 260930. Sans séparateurs ni conservation des zéros initiaux. Ni
# durée, ni horodatage Unix, ni TRUE/FALSE.

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) est entièrement fournie : division arrondie vers le bas et MOD 100 extraient
    # le mois. day contient les deux derniers chiffres ; shortYear est une année abrégée. 260930
    # donne 26, 9, 30.

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- MonthPart(stamp) est entièrement fournie : division arrondie vers le bas et MOD 100 extraient le mois. day contient les deux derniers chiffres ; shortYear est une année abrégée. 260930 donne 26, 9, 30.

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
