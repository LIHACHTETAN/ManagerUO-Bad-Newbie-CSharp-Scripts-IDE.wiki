# CLng

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Arrondit un nombre entier, par exemple un délai calculé ou une limite d’objets.

## Syntaxe exacte

```text
CLng(value:Any) -> Integer
```

## Paramètres

- `value` — Un Integer/Decimal ou String numérique obligatoire, avec point et exposant facultatif, indépendamment de la langue. "0x0EED" n’est pas numérique ici. Texte invalide, Array, Object et Unit deviennent 0. Vérifiez la saisie avec IsNumeric.

## Retour

Integer signé sur 32 bits : les moitiés s’éloignent de zéro, 2.5 -> 3, -2.5 -> -3. CInt et CLng partagent la même implémentation ; CLng ne produit pas 64 bits. Utilisez des valeurs finies dont le résultat arrondi tient dans -2147483648..2147483647. Ce n’est pas un Boolean. Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

## Comportement

- Calcul local, sans paquet ni cible ni action de jeu. BasicDouble analyse d’abord le texte numérique indépendamment de la langue. Les règles du moteur diffèrent de VB.NET. Decimal stocke un double ; CInt/CLng arrondissent les moitiés loin de zéro.
- Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

### Fonctions internes : de l’appel au résultat

Calcul local, sans paquet ni cible ni action de jeu. BasicDouble analyse d’abord le texte numérique indépendamment de la langue. Les règles du moteur diffèrent de VB.NET. Decimal stocke un double ; CInt/CLng arrondissent les moitiés loin de zéro.

#### 1. BasicDouble

Un Integer/Decimal ou String numérique obligatoire, avec point et exposant facultatif, indépendamment de la langue. "0x0EED" n’est pas numérique ici. Texte invalide, Array, Object et Unit deviennent 0. Vérifiez la saisie avec IsNumeric.

Decimal / double

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicDouble`.

#### 2. Register

Arrondit un nombre entier, par exemple un délai calculé ou une limite d’objets.

Integer signé sur 32 bits : les moitiés s’éloignent de zéro, 2.5 -> 3, -2.5 -> -3. CInt et CLng partagent la même implémentation ; CLng ne produit pas 64 bits. Utilisez des valeurs finies dont le résultat arrondi tient dans -2147483648..2147483647. Ce n’est pas un Boolean.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

#### 3. BasicInteger

Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN, l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ; FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un texte invalide reste converti en 0.

Integer / TRY / CATCH / FINALLY

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicInteger`.




## Exemples

### CLng — 1

```vb
# CLng — 1
#
# Arrondit un nombre entier, par exemple un délai calculé ou une limite d’objets.
#
# Integer signé sur 32 bits : les moitiés s’éloignent de zéro, 2.5 -> 3, -2.5 -> -3. CInt et
# CLng partagent la même implémentation ; CLng ne produit pas 64 bits. Utilisez des valeurs
# finies dont le résultat arrondi tient dans -2147483648..2147483647. Ce n’est pas un Boolean.
# Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN,
# l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ;
# FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni
# borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un
# texte invalide reste converti en 0.

SUB Main()
    # value=2.5. Main renvoie Integer 3, en arrondissant la moitié loin de zéro, et non 2 par
    # arrondi au pair.

    RETURN CLng(2.5)
END SUB
```

**Explication des paramètres et du déroulement:**

- value=2.5. Main renvoie Integer 3, en arrondissant la moitié loin de zéro, et non 2 par arrondi au pair.

### CLng — 2

```vb
# CLng — 2
#
# Arrondit un nombre entier, par exemple un délai calculé ou une limite d’objets.
#
# Integer signé sur 32 bits : les moitiés s’éloignent de zéro, 2.5 -> 3, -2.5 -> -3. CInt et
# CLng partagent la même implémentation ; CLng ne produit pas 64 bits. Utilisez des valeurs
# finies dont le résultat arrondi tient dans -2147483648..2147483647. Ce n’est pas un Boolean.
# Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN,
# l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ;
# FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni
# borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un
# texte invalide reste converti en 0.

SUB Main()
    # offset=-2.5 est un décalage signé de coordonnée. Main renvoie -3 sans déplacer le personnage.

    VAR offset = -2.5
    RETURN CLng(offset)
END SUB
```

**Explication des paramètres et du déroulement:**

- offset=-2.5 est un décalage signé de coordonnée. Main renvoie -3 sans déplacer le personnage.

### CLng — 3

```vb
# CLng — 3
#
# Arrondit un nombre entier, par exemple un délai calculé ou une limite d’objets.
#
# Integer signé sur 32 bits : les moitiés s’éloignent de zéro, 2.5 -> 3, -2.5 -> -3. CInt et
# CLng partagent la même implémentation ; CLng ne produit pas 64 bits. Utilisez des valeurs
# finies dont le résultat arrondi tient dans -2147483648..2147483647. Ce n’est pas un Boolean.
# Après arrondi, le résultat doit être fini et compris entre -2147483648 et 2147483647. NaN,
# l’infini et un résultat hors limites provoquent une erreur interceptable par TRY/CATCH ;
# FINALLY s’exécute. Une affectation échouée conserve la valeur précédente. Le résultat n’est ni
# borné ni remplacé par le plus petit Integer. Cette règle concerne CInt, CLng, Int et Fix ; un
# texte invalide reste converti en 0.

SUB Main()
    # ReadDelay reçoit secondsText="0.35". IsNumeric vérifie l’écriture, CDbl lit les secondes.
    # Texte invalide, NaN ou valeur hors de 0.1..5 secondes donnent -1. Sinon multiplication par
    # 1000 puis arrondi : Main renvoie 350 millisecondes. Le helper prépare un délai mais n’attend
    # pas.

    RETURN ReadDelay("0.35")
END SUB

SUB ReadDelay(secondsText)
    IF NOT IsNumeric(secondsText) THEN
        RETURN -1
    END IF
    VAR seconds = CDbl(secondsText)
    IF CStr(seconds) = "NaN" OR seconds < 0.1 OR seconds > 5 THEN
        RETURN -1
    END IF
    RETURN CLng(seconds * 1000)
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadDelay reçoit secondsText="0.35". IsNumeric vérifie l’écriture, CDbl lit les secondes. Texte invalide, NaN ou valeur hors de 0.1..5 secondes donnent -1. Sinon multiplication par 1000 puis arrondi : Main renvoie 350 millisecondes. Le helper prépare un délai mais n’attend pas.

---

[ru](API-CLng) · [en](API-CLng-en) · [uk](API-CLng-uk) · [de](API-CLng-de) · [fr](API-CLng-fr) · [it](API-CLng-it) · [es](API-CLng-es) · [zh-tw](API-CLng-zh-tw) · [ja](API-CLng-ja) · [ko](API-CLng-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
