# CLng

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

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

Integer signé sur 32 bits : les moitiés s’éloignent de zéro, 2.5 -> 3, -2.5 -> -3. CInt et CLng partagent la même implémentation ; CLng ne produit pas 64 bits. Utilisez des valeurs finies dont le résultat arrondi tient dans -2147483648..2147483647. Ce n’est pas un Boolean.

## Comportement

- Calcul local, sans paquet ni cible ni action de jeu. BasicDouble analyse d’abord le texte numérique indépendamment de la langue. Les règles du moteur diffèrent de VB.NET. Decimal stocke un double ; CInt/CLng arrondissent les moitiés loin de zéro.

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

[Русский](API-CLng) · [English](API-CLng-en) · [Українська](API-CLng-uk) · [Français](API-CLng-fr) · [Deutsch](API-CLng-de) · [Italiano](API-CLng-it) · [Español](API-CLng-es) · [繁體中文](API-CLng-zh-tw) · [日本語](API-CLng-ja) · [한국어](API-CLng-ko)
