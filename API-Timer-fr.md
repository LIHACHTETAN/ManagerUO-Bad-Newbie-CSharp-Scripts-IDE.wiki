# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les secondes écoulées du runtime, partie fractionnaire comprise, pour mesurer les durées et borner une attente.

## Syntaxe exacte

```text
Timer() -> Decimal
```

## Paramètres

Aucun paramètre.

## Retour

Decimal en secondes. 399 ms donnent environ 0.399. Ni Integer, ni Boolean, ni date, ni secondes depuis minuit.

## Comportement

- Aucun paramètre ni forme avec arguments. Les parenthèses vides lisent seulement l’horloge : aucune attente, création de minuterie ou émission de paquet.
- L’origine appartient à cette instance du runtime. Une nouvelle procédure lancée peut obtenir une nouvelle horloge. Ne comparez pas plusieurs exécutions et ne conservez pas ces valeurs comme dates absolues. Le temps réel avance pendant WAIT et la pause du script.
- UO.Timer() : dixièmes de seconde ; Now() : millisecondes ; Timer() : secondes Decimal. Utilisez la même fonction pour les deux lectures. Ces noms n’ont pas la même sémantique que leurs homonymes Visual Basic.
- Pas de saturation Int32. La précision dépend du chronomètre monotone et de la représentation flottante, sans garantie de précision de l’ordonnanceur.
- Il s’agit de votre délai, pas de la récupération serveur d’une compétence ou d’un sort, ni d’une confirmation de réussite. Les restrictions serveur ne sont pas contournées.

### Fonctions internes : de l’appel au résultat

Étapes C# internes réelles. Les fonctions auxiliaires des exemples sont définies entièrement, ce ne sont pas des commandes supplémentaires du runtime.

#### 1. Register

Register associe Timer à timeSource.SinceStart.TotalSeconds et renvoie Decimal.

Decimal en secondes. 399 ms donnent environ 0.399. Ni Integer, ni Boolean, ni date, ni secondes depuis minuit.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Le constructeur RealTimeSource démarre une Stopwatch. get_SinceStart renvoie le temps monotone écoulé, indépendant des modifications de l’horloge calendaire du PC. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. L’origine appartient à cette instance du runtime. Une nouvelle procédure lancée peut obtenir une nouvelle horloge. Ne comparez pas plusieurs exécutions et ne conservez pas ces valeurs comme dates absolues. Le temps réel avance pendant WAIT et la pause du script.


## Exemples

### Mesurer la durée d’une opération

```vb
# Mesurer la durée d’une opération
#
# Lit les secondes écoulées du runtime, partie fractionnaire comprise, pour mesurer les durées
# et borner une attente.
#
# Decimal en secondes. 399 ms donnent environ 0.399. Ni Integer, ni Boolean, ni date, ni
# secondes depuis minuit.

SUB Main()
    # WAIT(250) demande 250 ms ; le délai réel peut être supérieur. Divisez la différence de deux
    # lectures par 1.0 pour obtenir des secondes. UO.Timer a une résolution de 100 ms.

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT(250) demande 250 ms ; le délai réel peut être supérieur. Divisez la différence de deux lectures par 1.0 pour obtenir des secondes. UO.Timer a une résolution de 100 ms.

### Attendre environ trois secondes au maximum un curseur déjà demandé

```vb
# Attendre environ trois secondes au maximum un curseur déjà demandé
#
# Lit les secondes écoulées du runtime, partie fractionnaire comprise, pour mesurer les durées
# et borner une attente.
#
# Decimal en secondes. 399 ms donnent environ 0.399. Ni Integer, ni Boolean, ni date, ni
# secondes depuis minuit.

SUB Main()
    # La limite 3.0 utilise les unités de cette fonction. WAIT(50) cède l’exécution entre les
    # vérifications. UO.Targeting vérifie un curseur ; aucun sort ni ciblage n’est lancé. La boucle
    # finit si le curseur n’apparaît pas.
    # L’interrogation et l’ordonnanceur peuvent prolonger le délai ; l’état du curseur est relu à la
    # fin.

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La limite 3.0 utilise les unités de cette fonction. WAIT(50) cède l’exécution entre les vérifications. UO.Targeting vérifie un curseur ; aucun sort ni ciblage n’est lancé. La boucle finit si le curseur n’apparaît pas.
- L’interrogation et l’ordonnanceur peuvent prolonger le délai ; l’état du curseur est relu à la fin.

### Un intervalle réutilisable entre tentatives

```vb
# Un intervalle réutilisable entre tentatives
#
# Lit les secondes écoulées du runtime, partie fractionnaire comprise, pour mesurer les durées
# et borner une attente.
#
# Decimal en secondes. 399 ms donnent environ 0.399. Ni Integer, ni Boolean, ni date, ni
# secondes depuis minuit.

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval) est entièrement définie sous Main. interval=0.5
    # représente une demi-seconde. Intervalle négatif, horloge inversée et plafond Integer donnent
    # FALSE ; la borne du délai est incluse.
    # Il s’agit de votre délai, pas de la récupération serveur d’une compétence ou d’un sort, ni
    # d’une confirmation de réussite. Les restrictions serveur ne sont pas contournées.

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- IntervalPassed(started,current,interval) est entièrement définie sous Main. interval=0.5 représente une demi-seconde. Intervalle négatif, horloge inversée et plafond Integer donnent FALSE ; la borne du délai est incluse.
- Il s’agit de votre délai, pas de la récupération serveur d’une compétence ou d’un sort, ni d’une confirmation de réussite. Les restrictions serveur ne sont pas contournées.

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
