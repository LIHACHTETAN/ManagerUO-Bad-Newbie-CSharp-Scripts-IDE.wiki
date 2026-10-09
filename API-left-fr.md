# left

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie une partie d'une chaîne depuis le début.

## Syntaxe exacte

```text
left(str:String, length:Integer) -> String
```

## Paramètres

- `str` — Texte source.
- `length` — Nombre d'unités UTF-16. Une valeur négative est remplacée par 0 ; trop grand est limité par la longueur de la chaîne.

## Retour

String - pièce sélectionnée. length<=0 renvoie une chaîne vide ; avec length>=Len(str), l'intégralité du texte source est renvoyée.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Left

Renvoie une partie d'une chaîne depuis le début. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
public static string Left(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(0, length);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; fonction `Left`.

Résultat de la commande externe : String - pièce sélectionnée. length<=0 renvoie une chaîne vide ; avec length>=Len(str), l'intégralité du texte source est renvoyée.


## Exemples

### Sélectionnez trois caractères

```vb
# Sélectionnez trois caractères
#
# Renvoie une partie d'une chaîne depuis le début.
#
# String - pièce sélectionnée. length<=0 renvoie une chaîne vide ; avec length>=Len(str),
# l'intégralité du texte source est renvoyée.

SUB Main()
    # str="abcdef", length=3 ; la lecture commence depuis le début.
    # Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # str="abcdef", length=3 ; la lecture commence depuis le début.
    VAR result = left('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- str="abcdef", length=3 ; la lecture commence depuis le début.
- Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre que.

### Longueur plus longue que le texte

```vb
# Longueur plus longue que le texte
#
# Renvoie une partie d'une chaîne depuis le début.
#
# String - pièce sélectionnée. length<=0 renvoie une chaîne vide ; avec length>=Len(str),
# l'intégralité du texte source est renvoyée.

SUB Main()
    # length=100 est limité à trois symboles disponibles.
    # Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # length=100 est limité à trois symboles disponibles.
    VAR result = left('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- length=100 est limité à trois symboles disponibles.
- Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre que.

### Quantité nulle

```vb
# Quantité nulle
#
# Renvoie une partie d'une chaîne depuis le début.
#
# String - pièce sélectionnée. length<=0 renvoie une chaîne vide ; avec length>=Len(str),
# l'intégralité du texte source est renvoyée.

SUB Main()
    # Zéro signifie la partie vide, pas la chaîne entière.
    # Résultat attendu : chaîne vide. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # Zéro signifie la partie vide, pas la chaîne entière.
    VAR result = left('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Zéro signifie la partie vide, pas la chaîne entière.
- Résultat attendu : chaîne vide. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-left) · [en](API-left-en) · [uk](API-left-uk) · [de](API-left-de) · [fr](API-left-fr) · [it](API-left-it) · [es](API-left-es) · [zh-tw](API-left-zh-tw) · [ja](API-left-ja) · [ko](API-left-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
