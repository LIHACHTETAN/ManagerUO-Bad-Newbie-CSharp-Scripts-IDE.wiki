# Now

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les millisecondes écoulées du runtime pour les délais courts. Dans ce moteur, Now() ne renvoie pas une date.

## Syntaxe exacte

```text
Now() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer 0..2147483647 millisecondes. 399 ms donnent 399. Une mesure, pas un Boolean ni une date.

## Comportement

- Aucun paramètre ni forme avec arguments. Les parenthèses vides lisent seulement l’horloge : aucune attente, création de minuterie ou émission de paquet.
- L’origine appartient à cette instance du runtime. Une nouvelle procédure lancée peut obtenir une nouvelle horloge. Ne comparez pas plusieurs exécutions et ne conservez pas ces valeurs comme dates absolues. Le temps réel avance pendant WAIT et la pause du script.
- UO.Timer() : dixièmes de seconde ; Now() : millisecondes ; Timer() : secondes Decimal. Utilisez la même fonction pour les deux lectures. Ces noms n’ont pas la même sémantique que leurs homonymes Visual Basic.
- Les fractions de milliseconde sont tronquées. Après environ 24.85 jours, la valeur reste à 2147483647 sans débordement.
- Il s’agit de votre délai, pas de la récupération serveur d’une compétence ou d’un sort, ni d’une confirmation de réussite. Les restrictions serveur ne sont pas contournées.

### Fonctions internes : de l’appel au résultat

Étapes C# internes réelles. Les fonctions auxiliaires des exemples sont définies entièrement, ce ne sont pas des commandes supplémentaires du runtime.

#### 1. Now

floor(max(0, min(2147483647, millisecondes))).

Integer 0..2147483647 millisecondes. 399 ms donnent 399. Une mesure, pas un Boolean ni une date.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Now`.

Le constructeur RealTimeSource démarre une Stopwatch. get_SinceStart renvoie le temps monotone écoulé, indépendant des modifications de l’horloge calendaire du PC. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. L’origine appartient à cette instance du runtime. Une nouvelle procédure lancée peut obtenir une nouvelle horloge. Ne comparez pas plusieurs exécutions et ne conservez pas ces valeurs comme dates absolues. Le temps réel avance pendant WAIT et la pause du script.


## Exemples

### Mesurer la durée d’une opération

```vb
# Mesurer la durée d’une opération
#
# Lit les millisecondes écoulées du runtime pour les délais courts. Dans ce moteur, Now() ne
# renvoie pas une date.
#
# Integer 0..2147483647 millisecondes. 399 ms donnent 399. Une mesure, pas un Boolean ni une
# date.

SUB Main()
    # WAIT(250) demande 250 ms ; le délai réel peut être supérieur. Divisez la différence de deux
    # lectures par 1000.0 pour obtenir des secondes. UO.Timer a une résolution de 100 ms.

    VAR started = Now()
    WAIT(250)
    VAR elapsed = Now() - started
    VAR seconds = elapsed / 1000.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Explication des paramètres et du déroulement:**

- WAIT(250) demande 250 ms ; le délai réel peut être supérieur. Divisez la différence de deux lectures par 1000.0 pour obtenir des secondes. UO.Timer a une résolution de 100 ms.

### Attendre environ trois secondes au maximum un curseur déjà demandé

```vb
# Attendre environ trois secondes au maximum un curseur déjà demandé
#
# Lit les millisecondes écoulées du runtime pour les délais courts. Dans ce moteur, Now() ne
# renvoie pas une date.
#
# Integer 0..2147483647 millisecondes. 399 ms donnent 399. Une mesure, pas un Boolean ni une
# date.

SUB Main()
    # La limite 3000 utilise les unités de cette fonction. WAIT(50) cède l’exécution entre les
    # vérifications. UO.Targeting vérifie un curseur ; aucun sort ni ciblage n’est lancé. La boucle
    # finit si le curseur n’apparaît pas.
    # La vérification supplémentaire de saturation termine aussi l’attente lorsque le compteur
    # Integer atteint son plafond. L’état final du curseur est relu et peut changer entre les
    # lectures.

    VAR started = Now()
    WHILE Now() - started < 3000 AND NOT UO.Targeting()
        IF Now() >= 2147483647 THEN
            EXIT WHILE
        END IF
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

- La limite 3000 utilise les unités de cette fonction. WAIT(50) cède l’exécution entre les vérifications. UO.Targeting vérifie un curseur ; aucun sort ni ciblage n’est lancé. La boucle finit si le curseur n’apparaît pas.
- La vérification supplémentaire de saturation termine aussi l’attente lorsque le compteur Integer atteint son plafond. L’état final du curseur est relu et peut changer entre les lectures.

### Un intervalle réutilisable entre tentatives

```vb
# Un intervalle réutilisable entre tentatives
#
# Lit les millisecondes écoulées du runtime pour les délais courts. Dans ce moteur, Now() ne
# renvoie pas une date.
#
# Integer 0..2147483647 millisecondes. 399 ms donnent 399. Une mesure, pas un Boolean ni une
# date.

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) est entièrement définie sous Main. interval=500
    # représente une demi-seconde. Intervalle négatif, horloge inversée et plafond Integer donnent
    # FALSE ; la borne du délai est incluse.
    # Il s’agit de votre délai, pas de la récupération serveur d’une compétence ou d’un sort, ni
    # d’une confirmation de réussite. Les restrictions serveur ne sont pas contournées.

    VAR started = Now()
    WAIT(500)
    VAR ready = IntervalPassed(started, Now(), 500)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- IntervalPassed(started,current,interval) est entièrement définie sous Main. interval=500 représente une demi-seconde. Intervalle négatif, horloge inversée et plafond Integer donnent FALSE ; la borne du délai est incluse.
- Il s’agit de votre délai, pas de la récupération serveur d’une compétence ou d’un sort, ni d’une confirmation de réussite. Les restrictions serveur ne sont pas contournées.

---

[ru](API-Now) · [en](API-Now-en) · [uk](API-Now-uk) · [de](API-Now-de) · [fr](API-Now-fr) · [it](API-Now-it) · [es](API-Now-es) · [zh-tw](API-Now-zh-tw) · [ja](API-Now-ja) · [ko](API-Now-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
