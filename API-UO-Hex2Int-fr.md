# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Convertit une valeur numérique ou un texte numérique en Integer.

## Syntaxe exacte

```text
UO.Hex2Int(value:Any) -> Integer
```

## Paramètres

- `value` — Texte Integer, Decimal, decimal ou texte hex avec 0x. Les espaces sur les bords et le panneau sont autorisés. Les chaînes d'alias "self"/"lasttarget" ne sont pas autorisées ici.

## Retour

Integer avec embouts 32 ; hex 0xFFFFFFFF donne -1. Decimal est tronqué à zéro avec une vérification de plage. Array et Unit dans NumberConversions.ToInt donnent 0.

## Comportement

- Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, type non pris en charge - InvalidCastException ; débordement Decimal - erreur de conversion.
- Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Hex2Int

Convertit une valeur numérique ou un texte numérique en Integer.

Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, type non pris en charge - InvalidCastException ; débordement Decimal - erreur de conversion.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Hex2Int`.

#### 2. ToInt

Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, type non pris en charge - InvalidCastException ; débordement Decimal - erreur de conversion.

Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; fonction `ToInt`.

#### 3. TryStr2Int

Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

Integer avec embouts 32 ; hex 0xFFFFFFFF donne -1. Decimal est tronqué à zéro avec une vérification de plage. Array et Unit dans NumberConversions.ToInt donnent 0.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; fonction `TryStr2Int`.

Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Convertit une valeur numérique ou un texte numérique en Integer.
#
# Integer avec embouts 32 ; hex 0xFFFFFFFF donne -1. Decimal est tronqué à zéro avec une vérification de plage.
# Array et Unit dans NumberConversions.ToInt donnent 0.

Sub Main()
    # Convertit une valeur numérique ou un texte numérique en Integer.

    # Convertit une valeur numérique ou un texte numérique en Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Convertit une valeur numérique ou un texte numérique en Integer.

### Option explicite

```vb
# Option explicite
#
# Convertit une valeur numérique ou un texte numérique en Integer.
#
# Integer avec embouts 32 ; hex 0xFFFFFFFF donne -1. Decimal est tronqué à zéro avec une vérification de plage.
# Array et Unit dans NumberConversions.ToInt donnent 0.

Sub Main()
    # Malgré le nom, le texte décimal est accepté. Le texte incorrect donne FormatException,
    # type non pris en charge - InvalidCastException ; débordement Decimal - erreur de conversion.

    # Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, type non pris en charge - InvalidCastException ; débordement Decimal - erreur de conversion.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Explication des paramètres et du déroulement:**

- Malgré le nom, le texte décimal est accepté. Un texte invalide donne FormatException, type non pris en charge - InvalidCastException ; débordement Decimal - erreur de conversion.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Convertit une valeur numérique ou un texte numérique en Integer.
#
# Integer avec embouts 32 ; hex 0xFFFFFFFF donne -1. Decimal est tronqué à zéro avec une vérification de plage.
# Array et Unit dans NumberConversions.ToInt donnent 0.

Sub Main()
    # Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

    # Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Explication des paramètres et du déroulement:**

- Formatage inversé - UO.Int2Hex. Une transformation ne prouve pas l'existence d'un objet.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
