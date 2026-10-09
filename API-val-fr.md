# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Analyse la chaîne entière sous forme d'entier ou de fraction.

## Syntaxe exacte

```text
val(str:String) -> Any
```

## Paramètres

- `str` — Texte numérique avec signe facultatif, espaces extérieurs, point décimal et exposant. Hex 0x n'est pas pris en charge : utilisez ASC(text,fallback) ou UO.Hex2Int.

## Retour

Integer, si vous avez réussi à démonter Int32 ; sinon Decimal, s'il était possible de démonter double ; sinon Integer 0. Une entrée invalide ne peut pas être distinguée par un résultat du nombre 0. Dans Decimal, c'est le double qui est utilisé, et non le type financier decimal.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. Val

Analyse la chaîne entière sous forme d'entier ou de fraction.

Formulaires enregistrés :
```text
val(str:String) -> Any
```

S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.

Fragment testé C# :
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; fonction `Val`.

Integer, si vous avez réussi à démonter Int32 ; sinon Decimal, s'il était possible de démonter double ; sinon Integer 0. Une entrée invalide ne peut pas être distinguée par un résultat du nombre 0. Dans Decimal, c'est le double qui est utilisé, et non le type financier decimal.


## Exemples

### Quantité entière

```vb
# Quantité entière
#
# Analyse la chaîne entière sous forme d'entier ou de fraction.
#
# Integer, si vous avez réussi à démonter Int32 ; sinon Decimal, s'il était possible de démonter double ; sinon
# Integer 0. Une entrée invalide ne peut pas être distinguée par un résultat du nombre 0. À l'intérieur du Decimal
# double est utilisé, et non le type financier decimal.

SUB Main()
    # La gamme entière s'intègre dans Int32.
    # Résultat attendu : 350 (Integer). result stocke le résultat de l'expression ; Print uniquement
    # le montre.

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- La gamme entière s'intègre dans Int32.
- Résultat attendu : 350 (Integer). result stocke le résultat de l'expression ; Print ne le montre que.

### Fraction avec exposant

```vb
# Fraction avec exposant
#
# Analyse la chaîne entière sous forme d'entier ou de fraction.
#
# Integer, si vous avez réussi à démonter Int32 ; sinon Decimal, s'il était possible de démonter double ; sinon
# Integer 0. Une entrée invalide ne peut pas être distinguée par un résultat du nombre 0. À l'intérieur du Decimal
# double est utilisé, et non le type financier decimal.

SUB Main()
    # L'exposant est autorisé pour l'analyse fractionnaire ; le point est utilisé.
    # Résultat attendu : 125 (Decimal). result stocke le résultat de l'expression ; Print uniquement
    # le montre.

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'exposant est autorisé pour l'analyse fractionnaire ; le point est utilisé.
- Résultat attendu : 125 (Decimal). result stocke le résultat de l'expression ; Print ne le montre que.

### Texte avec un suffixe superflu

```vb
# Texte avec un suffixe superflu
#
# Analyse la chaîne entière sous forme d'entier ou de fraction.
#
# Integer, si vous avez réussi à démonter Int32 ; sinon Decimal, s'il était possible de démonter double ; sinon
# Integer 0. Une entrée invalide ne peut pas être distinguée par un résultat du nombre 0. À l'intérieur du Decimal
# double est utilisé, et non le type financier decimal.

SUB Main()
    # Contrairement à certaines implémentations de BASIC, le préfixe 50 n'est pas extrait séparément.
    # Résultat attendu : 0 (Integer). result stocke le résultat de l'expression ; Print uniquement
    # le montre.

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Contrairement à certaines implémentations de BASIC, le préfixe 50 n'est pas extrait séparément.
- Résultat attendu : 0 (Integer). result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
