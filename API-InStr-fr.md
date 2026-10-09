# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Trouve la première occurrence d’un texte, comme le séparateur entre nom et valeur d’un paramètre ou un mot dans un message déjà lu.

## Syntaxe exacte

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## Paramètres

- `value` — Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même.
- `search` — Sous-chaîne recherchée, éventuellement "". Pour ignorer la casse, appliquer LCase aux deux textes au préalable ; ce n’est pas un mode de la fonction.
- `start` — Premier argument facultatif de InStr(start,value,search), position inclusive à partir de 1. Absent ou start <= 1 signifie le début. start > Len(value)+1 donne 0.

## Retour

Integer : première position trouvée à partir de 1, sinon 0. Recherche vide : position choisie, même Len(value)+1. Position, pas Boolean : 5 ne vaut pas True (1). Tester result > 0.

## Comportement

- Traitement local sans paquet ni action de jeu ; entrée inchangée. Positions et longueurs comptent les unités UTF-16 : un emoji peut en utiliser deux, pas des octets UTF-8 ni des caractères visibles. Recherche exacte et sensible à la casse, sans argument supplémentaire de comparaison ou d’expression régulière.
- [InStr](API-InStr-fr) · [InStrRev](API-InStrRev-fr) · [mid](API-mid-fr)

### Fonctions internes : de l’appel au résultat

Traitement local sans paquet ni action de jeu ; entrée inchangée. Positions et longueurs comptent les unités UTF-16 : un emoji peut en utiliser deux, pas des octets UTF-8 ni des caractères visibles. Recherche exacte et sensible à la casse, sans argument supplémentaire de comparaison ou d’expression régulière.

#### 1. BasicInStr

Texte d’entrée, par exemple paramètre ou ligne de journal déjà lue. La fonction ne lit pas le journal elle-même. Sous-chaîne recherchée, éventuellement "". Pour ignorer la casse, appliquer LCase aux deux textes au préalable ; ce n’est pas un mode de la fonction. Premier argument facultatif de InStr(start,value,search), position inclusive à partir de 1. Absent ou start <= 1 signifie le début. start > Len(value)+1 donne 0.

Integer : première position trouvée à partir de 1, sinon 0. Recherche vide : position choisie, même Len(value)+1. Position, pas Boolean : 5 ne vaut pas True (1). Tester result > 0.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicInStr`.




## Exemples

### InStr — 1

```vb
# InStr — 1
#
# Trouve la première occurrence d’un texte, comme le séparateur entre nom et valeur d’un
# paramètre ou un mot dans un message déjà lu.
#
# Integer : première position trouvée à partir de 1, sinon 0. Recherche vide : position choisie,
# même Len(value)+1. Position, pas Boolean : 5 ne vaut pas True (1). Tester result > 0.

SUB Main()
    # ReadSetting reçoit "loot=gold". InStr trouve = à 5 ; p < 2 rejette absence de = ou nom vide.
    # Mid(text,p+1) part de 6 et renvoie gold. Valeur vide autorisée ; aucun paramètre sauvegardé.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**Explication des paramètres et du déroulement:**

- ReadSetting reçoit "loot=gold". InStr trouve = à 5 ; p < 2 rejette absence de = ou nom vide. Mid(text,p+1) part de 6 et renvoie gold. Valeur vide autorisée ; aucun paramètre sauvegardé.

### InStr — 2

```vb
# InStr — 2
#
# Trouve la première occurrence d’un texte, comme le séparateur entre nom et valeur d’un
# paramètre ou un mot dans un message déjà lu.
#
# Integer : première position trouvée à partir de 1, sinon 0. Recherche vide : position choisie,
# même Len(value)+1. Position, pas Boolean : 5 ne vaut pas True (1). Tester result > 0.

SUB Main()
    # CountMatches reçoit text="aaaa", needle="aa" et renvoie 2 occurrences sans chevauchement.
    # Départ suivant : p + Len(needle). needle vide donne 0 pour éviter une boucle bloquée ; aucun
    # résultat donne aussi 0.

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**Explication des paramètres et du déroulement:**

- CountMatches reçoit text="aaaa", needle="aa" et renvoie 2 occurrences sans chevauchement. Départ suivant : p + Len(needle). needle vide donne 0 pour éviter une boucle bloquée ; aucun résultat donne aussi 0.

### InStr — 3

```vb
# InStr — 3
#
# Trouve la première occurrence d’un texte, comme le séparateur entre nom et valeur d’un
# paramètre ou un mot dans un message déjà lu.
#
# Integer : première position trouvée à partir de 1, sinon 0. Recherche vide : position choisie,
# même Len(value)+1. Position, pas Boolean : 5 ne vaut pas True (1). Tester result > 0.

SUB Main()
    # MentionsBackpack reçoit le texte déjà lu "You put logs in your backpack.". Après LCase,
    # backpack à une position > 0 fait renvoyer 1. Ce n’est pas une preuve de déplacement : un
    # message négatif avec ce mot convient aussi. Adapter le mot aux autres langues.

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**Explication des paramètres et du déroulement:**

- MentionsBackpack reçoit le texte déjà lu "You put logs in your backpack.". Après LCase, backpack à une position > 0 fait renvoyer 1. Ce n’est pas une preuve de déplacement : un message négatif avec ce mot convient aussi. Adapter le mot aux autres langues.

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
