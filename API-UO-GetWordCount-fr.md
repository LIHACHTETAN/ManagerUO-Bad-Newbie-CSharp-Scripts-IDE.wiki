# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Compte les champs non vides pour vérifier le nombre de coordonnées ou borner une boucle sur une liste.

## Syntaxe exacte

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## Paramètres

- `value` — Chaîne d’entrée. Seul ce texte est analysé ; aucune lecture automatique du journal, des fichiers, de l’équipement ou du monde.
- `delimiter` — Séparateur facultatif. Absent, "" ou un espace " " désigne tous les blancs Unicode, dont tabulations et sauts de ligne. Sinon il s’agit de la séquence complète exacte : "::" signifie deux deux-points consécutifs. Les parties vides sont supprimées ; les autres ne sont pas rognées.

## Retour

Integer : nombre de parties non vides. Une entrée vide ou composée uniquement de séparateurs donne 0. C’est un compteur, pas un Boolean : 2 est aussi valide ; tester count > 0 ou une quantité exacte.

## Comportement

- Opération locale, sans paquet ni action de jeu. GetWord/UO.GetWord et GetWordCount/UO.GetWordCount partagent respectivement leur traitement. Chaque appel redécoupe tout le texte. Mémoriser le compte avant une boucle ; pour de grandes analyses répétées, conserver les champs dans un tableau. Pas un analyseur CSV : les guillemets ne protègent pas les séparateurs et les colonnes vides sont perdues.
- [GetWord](API-GetWord-fr) · [GetWordCount](API-GetWordCount-fr) · [IsNumeric](API-IsNumeric-fr)

### Fonctions internes : de l’appel au résultat

Opération locale, sans paquet ni action de jeu. GetWord/UO.GetWord et GetWordCount/UO.GetWordCount partagent respectivement leur traitement. Chaque appel redécoupe tout le texte. Mémoriser le compte avant une boucle ; pour de grandes analyses répétées, conserver les champs dans un tableau. Pas un analyseur CSV : les guillemets ne protègent pas les séparateurs et les colonnes vides sont perdues.

#### 1. SplitWords

Chaîne d’entrée. Seul ce texte est analysé ; aucune lecture automatique du journal, des fichiers, de l’équipement ou du monde. Séparateur facultatif. Absent, "" ou un espace " " désigne tous les blancs Unicode, dont tabulations et sauts de ligne. Sinon il s’agit de la séquence complète exacte : "::" signifie deux deux-points consécutifs. Les parties vides sont supprimées ; les autres ne sont pas rognées.

String[]

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `SplitWords`.

#### 2. GetWordCount

Séparateur facultatif. Absent, "" ou un espace " " désigne tous les blancs Unicode, dont tabulations et sauts de ligne. Sinon il s’agit de la séquence complète exacte : "::" signifie deux deux-points consécutifs. Les parties vides sont supprimées ; les autres ne sont pas rognées.

Integer : nombre de parties non vides. Une entrée vide ou composée uniquement de séparateurs donne 0. C’est un compteur, pas un Boolean : 2 est aussi valide ; tester count > 0 ou une quantité exacte.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `GetWordCount`.




## Exemples

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# Compte les champs non vides pour vérifier le nombre de coordonnées ou borner une boucle sur
# une liste.
#
# Integer : nombre de parties non vides. Une entrée vide ou composée uniquement de séparateurs
# donne 0. C’est un compteur, pas un Boolean : 2 est aussi valide ; tester count > 0 ou une
# quantité exacte.

SUB Main()
    # HasPoint reçoit "1445 1690 0". Exactement trois mots numériques donnent 1, sinon 0. Vérifie le
    # format, pas la carte, les limites des coordonnées ou le passage. GetWordCount renvoie 3 ; le
    # helper produit le Boolean.
    # HasPoint refuse aussi NaN et les infinis que IsNumeric peut accepter. Les fractions finies
    # restent autorisées ; vérifier séparément les coordonnées entières avant déplacement.

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**Explication des paramètres et du déroulement:**

- HasPoint reçoit "1445 1690 0". Exactement trois mots numériques donnent 1, sinon 0. Vérifie le format, pas la carte, les limites des coordonnées ou le passage. GetWordCount renvoie 3 ; le helper produit le Boolean.
- HasPoint refuse aussi NaN et les infinis que IsNumeric peut accepter. Les fractions finies restent autorisées ; vérifier séparément les coordonnées entières avant déplacement.

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# Compte les champs non vides pour vérifier le nombre de coordonnées ou borner une boucle sur
# une liste.
#
# Integer : nombre de parties non vides. Une entrée vide ou composée uniquement de séparateurs
# donne 0. C’est un compteur, pas un Boolean : 2 est aussi valide ; tester count > 0 ou une
# quantité exacte.

SUB Main()
    # JoinPriorities compte une fois les trois parties non vides de "mage||tank|archer|", parcourt
    # 0..2 et renvoie "mage > tank > archer". Les | initiaux, finaux ou répétés ne créent pas de
    # priorité.

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**Explication des paramètres et du déroulement:**

- JoinPriorities compte une fois les trois parties non vides de "mage||tank|archer|", parcourt 0..2 et renvoie "mage > tank > archer". Les | initiaux, finaux ou répétés ne créent pas de priorité.

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# Compte les champs non vides pour vérifier le nombre de coordonnées ou borner une boucle sur
# une liste.
#
# Integer : nombre de parties non vides. Une entrée vide ou composée uniquement de séparateurs
# donne 0. C’est un compteur, pas un Boolean : 2 est aussi valide ; tester count > 0 ou une
# quantité exacte.

SUB Main()
    # CountPlaces reçoit "Britain::Bank:west::". :: donne deux champs en supprimant le dernier vide
    # : résultat 2. Le : isolé de Bank:west ne sépare rien. Un format de paramètre personnel, pas
    # une liste intégrée de villes.

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**Explication des paramètres et du déroulement:**

- CountPlaces reçoit "Britain::Bank:west::". :: donne deux champs en supprimant le dernier vide : résultat 2. Le : isolé de Bank:west ne sépare rien. Un format de paramètre personnel, pas une liste intégrée de villes.

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
