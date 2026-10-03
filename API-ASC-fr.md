# ASC

[API](Runtime-API-Manual) · [BASIC](Basic-Language-Manual)

[Русский](API-ASC) · [English](API-ASC-en) · [Українська](API-ASC-uk) · [Deutsch](API-ASC-de) · [Français](API-ASC-fr) · [Italiano](API-ASC-it) · [Español](API-ASC-es) · [繁體中文](API-ASC-zh-tw) · [日本語](API-ASC-ja) · [한국어](API-ASC-ko)

[ASC](API-ASC-fr) · [Chr](API-Chr-fr) · [len](API-len-fr) · [StrComp](API-StrComp-fr)

ClassicUO • Runtime API


Lit un code de caractère ou une valeur entière ; le nombre d’arguments choisit l’opération.

## Syntaxe exacte

```text
ASC(text:String, defaultValue:Integer) -> Integer
ASC(value:String) -> Integer
```

## Paramètres

- `value / text` — String : un argument lit la première unité UTF-16 ; deux analysent tout le texte décimal ou 0x hexadécimal avec signe et espaces externes.
- `defaultValue` — Integer de repli en cas d’échec, requis uniquement avec deux arguments.

## Retour

Integer : code 0..65535, ou 0 pour texte vide ; à deux arguments, Int32 ou repli. Le dépassement décimal échoue. Hex jusqu’à 0xFFFFFFFF représente des bits signés sur 32 bits : 0xFFFFFFFF vaut -1. Fractions et suffixes échouent.

## Comportement

- Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de script, déplacement d’objet ni contact serveur.
- Ce n’est pas un indicateur de succès. Unicode, pas ANSI dépendant de la langue ; un emoji donne son premier substitut. Choisir un repli hors de la plage autorisée pour éviter toute ambiguïté.

### Fonctions internes : de l’appel au résultat

Un argument lit text[0] ou zéro. Deux appellent TryStr2Int puis renvoient la valeur analysée ou le repli.

#### 1. BasicAsc / Asc / NumberConversions.TryStr2Int

Un argument lit text[0] ou zéro. Deux appellent TryStr2Int puis renvoient la valeur analysée ou le repli.

Integer : code 0..65535, ou 0 pour texte vide ; à deux arguments, Int32 ou repli. Le dépassement décimal échoue. Hex jusqu’à 0xFFFFFFFF représente des bits signés sur 32 bits : 0xFFFFFFFF vaut -1. Fractions et suffixes échouent.

Source du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicAsc / Asc / NumberConversions.TryStr2Int`.

Ce n’est pas un indicateur de succès. Unicode, pas ANSI dépendant de la langue ; un emoji donne son premier substitut. Choisir un repli hors de la plage autorisée pour éviter toute ambiguïté.


## Exemples

### Lire un chiffre

```vb
# Lire un chiffre
#
# Lit un code de caractère ou une valeur entière ; le nombre d’arguments choisit l’opération.
#
# Integer : code 0..65535, ou 0 pour texte vide ; à deux arguments, Int32 ou repli. Le
# dépassement décimal échoue. Hex jusqu’à 0xFFFFFFFF représente des bits signés sur 32 bits :
# 0xFFFFFFFF vaut -1. Fractions et suffixes échouent.

SUB Main()
    # ASC("7") = 55. Après vérification de 48..57, soustraire 48 donne 7.
    # Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de
    # script, déplacement d’objet ni contact serveur.

    Dim code = ASC("7")
    If code >= 48 AndAlso code <= 57 Then
        Return code - 48
    End If
    Return -1
END SUB
```

**Explication des paramètres et du déroulement:**

- ASC("7") = 55. Après vérification de 48..57, soustraire 48 donne 7.
- Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de script, déplacement d’objet ni contact serveur.

### Lire un graphique configuré

```vb
# Lire un graphique configuré
#
# Lit un code de caractère ou une valeur entière ; le nombre d’arguments choisit l’opération.
#
# Integer : code 0..65535, ou 0 pour texte vide ; à deux arguments, Int32 ou repli. Le
# dépassement décimal échoue. Hex jusqu’à 0xFFFFFFFF représente des bits signés sur 32 bits :
# 0xFFFFFFFF vaut -1. Fractions et suffixes échouent.

SUB Main()
    # "0x0EED" donne 3821 ; -1 indique ici une saisie invalide. Aucun objet déplacé.
    # Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de
    # script, déplacement d’objet ni contact serveur.

    Dim graphicText = "0x0EED"
    Dim graphic = ASC(graphicText, -1)
    If graphic = -1 Then
        Return "invalid graphic"
    End If
    Return graphic
END SUB
```

**Explication des paramètres et du déroulement:**

- "0x0EED" donne 3821 ; -1 indique ici une saisie invalide. Aucun objet déplacé.
- Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de script, déplacement d’objet ni contact serveur.

### Valider une quantité

```vb
# Valider une quantité
#
# Lit un code de caractère ou une valeur entière ; le nombre d’arguments choisit l’opération.
#
# Integer : code 0..65535, ou 0 pour texte vide ; à deux arguments, Int32 ou repli. Le
# dépassement décimal échoue. Hex jusqu’à 0xFFFFFFFF représente des bits signés sur 32 bits :
# 0xFFFFFFFF vaut -1. Fractions et suffixes échouent.

SUB Main()
    # ReadQuantity exige 1..100 : "invalid" donne -1, "50" donnerait 50. Aucune pile modifiée.
    # Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de
    # script, déplacement d’objet ni contact serveur.

    Return ReadQuantity("invalid", 1, 100)
END SUB

Function ReadQuantity(text, minimum, maximum)
    Dim quantity = ASC(text, -1)
    If quantity < minimum OrElse quantity > maximum Then
        Return -1
    End If
    Return quantity
End Function
```

**Explication des paramètres et du déroulement:**

- ReadQuantity exige 1..100 : "invalid" donne -1, "50" donnerait 50. Aucune pile modifiée.
- Traitement local de données d’exemple avec valeur de retour. Aucun message envoyé, arrêt de script, déplacement d’objet ni contact serveur.
