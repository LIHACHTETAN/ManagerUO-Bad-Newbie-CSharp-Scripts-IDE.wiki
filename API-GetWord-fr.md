# GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Extrait un mot ou un champ du texte, utile pour les coordonnées, priorités et paramètres sauvegardés du script.

## Syntaxe exacte

```text
GetWord(value:String, wordIndex:Integer) -> String
GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## Paramètres

- `value` — Chaîne d’entrée. Seul ce texte est analysé ; aucune lecture automatique du journal, des fichiers, de l’équipement ou du monde.
- `wordIndex` — Indice entier à partir de 0 : 0 est le premier mot, 1 le deuxième. Un indice négatif ou supérieur ou égal au nombre de mots renvoie une chaîne vide.
- `delimiter` — Séparateur facultatif. Absent, "" ou un espace " " désigne tous les blancs Unicode, dont tabulations et sauts de ligne. Sinon il s’agit de la séquence complète exacte : "::" signifie deux deux-points consécutifs. Les parties vides sont supprimées ; les autres ne sont pas rognées.

## Retour

String : partie non vide choisie, ou "" pour un indice absent. Du texte, pas un ID, type ou nombre ; pour un nombre, vérifier IsNumeric puis convertir.

## Comportement

- Opération locale, sans paquet ni action de jeu. GetWord/UO.GetWord et GetWordCount/UO.GetWordCount partagent respectivement leur traitement. Chaque appel redécoupe tout le texte. Mémoriser le compte avant une boucle ; pour de grandes analyses répétées, conserver les champs dans un tableau. Pas un analyseur CSV : les guillemets ne protègent pas les séparateurs et les colonnes vides sont perdues.
- [GetWord](API-GetWord-fr) · [GetWordCount](API-GetWordCount-fr) · [IsNumeric](API-IsNumeric-fr)

### Fonctions internes : de l’appel au résultat

Opération locale, sans paquet ni action de jeu. GetWord/UO.GetWord et GetWordCount/UO.GetWordCount partagent respectivement leur traitement. Chaque appel redécoupe tout le texte. Mémoriser le compte avant une boucle ; pour de grandes analyses répétées, conserver les champs dans un tableau. Pas un analyseur CSV : les guillemets ne protègent pas les séparateurs et les colonnes vides sont perdues.

#### 1. SplitWords

Chaîne d’entrée. Seul ce texte est analysé ; aucune lecture automatique du journal, des fichiers, de l’équipement ou du monde. Séparateur facultatif. Absent, "" ou un espace " " désigne tous les blancs Unicode, dont tabulations et sauts de ligne. Sinon il s’agit de la séquence complète exacte : "::" signifie deux deux-points consécutifs. Les parties vides sont supprimées ; les autres ne sont pas rognées.

String[]

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `SplitWords`.

#### 2. GetWord

Indice entier à partir de 0 : 0 est le premier mot, 1 le deuxième. Un indice négatif ou supérieur ou égal au nombre de mots renvoie une chaîne vide.

String : partie non vide choisie, ou "" pour un indice absent. Du texte, pas un ID, type ou nombre ; pour un nombre, vérifier IsNumeric puis convertir.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `GetWord`.




## Exemples

### GetWord — 1

```vb
# GetWord — 1
#
# Extrait un mot ou un champ du texte, utile pour les coordonnées, priorités et paramètres
# sauvegardés du script.
#
# String : partie non vide choisie, ou "" pour un indice absent. Du texte, pas un ID, type ou
# nombre ; pour un nombre, vérifier IsNumeric puis convertir.

SUB Main()
    # ReadX reçoit "move   1445 1690", vérifie trois mots et move. L’indice 1 choisit X ; IsNumeric
    # valide le texte, CInt renvoie 1445. Analyse seulement un paramètre, sans déplacement. Entrée
    # incorrecte : -1.
    # ReadX exige aussi X entier dans 0..65535 avant CInt ; NaN, infini et fractions sont refusés. Y
    # n’est pas vérifié ici.

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadX reçoit "move   1445 1690", vérifie trois mots et move. L’indice 1 choisit X ; IsNumeric valide le texte, CInt renvoie 1445. Analyse seulement un paramètre, sans déplacement. Entrée incorrecte : -1.
- ReadX exige aussi X entier dans 0..65535 avant CInt ; NaN, infini et fractions sont refusés. Y n’est pas vérifié ici.

### GetWord — 2

```vb
# GetWord — 2
#
# Extrait un mot ou un champ du texte, utile pour les coordonnées, priorités et paramètres
# sauvegardés du script.
#
# String : partie non vide choisie, ou "" pour un indice absent. Du texte, pas un ID, type ou
# nombre ; pour un nombre, vérifier IsNumeric puis convertir.

SUB Main()
    # PriorityAt reçoit "mage||tank|archer|" et index=1. | supprime les parties vides : résultat
    # tank. Noms libres, sans enregistrer ClassMask ni examiner les vêtements. Compter et
    # sélectionner avec les mêmes règles.

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN GetWord(names, index, "|")
END SUB
```

**Explication des paramètres et du déroulement:**

- PriorityAt reçoit "mage||tank|archer|" et index=1. | supprime les parties vides : résultat tank. Noms libres, sans enregistrer ClassMask ni examiner les vêtements. Compter et sélectionner avec les mêmes règles.

### GetWord — 3

```vb
# GetWord — 3
#
# Extrait un mot ou un champ du texte, utile pour les coordonnées, priorités et paramètres
# sauvegardés du script.
#
# String : partie non vide choisie, ou "" pour un indice absent. Du texte, pas un ID, type ou
# nombre ; pour un nombre, vérifier IsNumeric puis convertir.

SUB Main()
    # ReadPlace découpe "Britain::Bank:west" avec ::. L’indice 1 renvoie Bank:west, conservant le
    # deux-points isolé. Sans exactement deux parties non vides, le helper renvoie "". Les espaces
    # autour des parties restent.

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN GetWord(text, 1, "::")
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadPlace découpe "Britain::Bank:west" avec ::. L’indice 1 renvoie Bank:west, conservant le deux-points isolé. Sans exactement deux parties non vides, le helper renvoie "". Les espaces autour des parties restent.

---

[ru](API-GetWord) · [en](API-GetWord-en) · [uk](API-GetWord-uk) · [de](API-GetWord-de) · [fr](API-GetWord-fr) · [it](API-GetWord-it) · [es](API-GetWord-es) · [zh-tw](API-GetWord-zh-tw) · [ja](API-GetWord-ja) · [ko](API-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
