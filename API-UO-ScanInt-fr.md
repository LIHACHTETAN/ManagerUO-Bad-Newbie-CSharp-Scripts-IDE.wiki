# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.

## Syntaxe exacte

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## Paramètres

- `textValue` — Envoyez un SMS via ToString. Recherche la première correspondance de l'expression régulière [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — Integer, position zéro UTF-16. Limité à 0..text.Length ; pas un index de 1.

## Retour

Integer est le premier numéro de bit 32 reconnu. Il n'y a pas de correspondance ou le numéro ne correspond pas - 0 ; un vrai zéro donne également 0.

## Comportement

- Regex.Match s'applique à Substring(start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les numéros suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.
- Un start négatif devient 0, un start au-delà de la fin de la ligne devient text.Length et le résultat est 0. La ligne originale ne change pas.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ScanInt

Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.

Regex.Match s'applique à Substring(start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les numéros suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ScanInt`.

#### 2. TryStr2Int

Regex.Match s'applique à Substring(start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les numéros suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.

Integer est le premier numéro de bit 32 reconnu. Il n'y a pas de correspondance ou le numéro ne correspond pas - 0 ; un vrai zéro donne également 0.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; fonction `TryStr2Int`.

Un start négatif devient 0, un start au-delà de la fin de la ligne devient text.Length et le résultat est 0. La ligne originale ne change pas.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.
#
# Integer est le premier numéro de bit 32 reconnu. Il n'y a pas de correspondance ou le numéro ne correspond pas - 0 ;
# un vrai zéro donne également 0.

Sub Main()
    # Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.

    # Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**Explication des paramètres et du déroulement:**

- Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.

### Option explicite

```vb
# Option explicite
#
# Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.
#
# Integer est le premier numéro de bit 32 reconnu. Il n'y a pas de correspondance ou le numéro ne correspond pas - 0 ;
# un vrai zéro donne également 0.

Sub Main()
    # Regex.Match s'applique à Substring(start). Si la première correspondance ne parvient pas à se convertir
    # TryStr2Int, les numéros suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.

    # Regex.Match s'applique à Substring(start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les numéros suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**Explication des paramètres et du déroulement:**

- Regex.Match s'applique à Substring(start). Si la première correspondance ne parvient pas à convertir TryStr2Int, les numéros suivants ne sont pas recherchés. La partie fractionnaire, telle que .5, n'est pas incluse dans le jeton numérique.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Recherche le premier numéro decimal/hex signé dans la chaîne, en commençant à la position.
#
# Integer est le premier numéro de bit 32 reconnu. Il n'y a pas de correspondance ou le numéro ne correspond pas - 0 ;
# un vrai zéro donne également 0.

Sub Main()
    # Un start négatif devient 0, un start au-delà de la fin de la ligne devient text.Length et le résultat est 0. Originale
    # la ligne ne change pas.

    # Un start négatif devient 0, un start au-delà de la fin de la ligne devient text.Length et le résultat est 0. La ligne originale ne change pas.
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**Explication des paramètres et du déroulement:**

- Un start négatif devient 0, un start au-delà de la fin de la ligne devient text.Length et le résultat est 0. La ligne originale ne change pas.

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
