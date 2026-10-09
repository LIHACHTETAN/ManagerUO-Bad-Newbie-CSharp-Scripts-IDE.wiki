# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Répète un caractère un nombre de fois spécifié.

## Syntaxe exacte

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## Paramètres

- `count` — Nombre de répétitions ; <=0 donne une chaîne vide. Les très grands nombres nécessitent beaucoup de mémoire.
- `value` — La forme chaîne prend uniquement le premier UTF-16 de value, la chaîne vide sélectionne NUL. La forme numérique limite characterCode à la plage 0..65535 ; il s'agit d'un UTF-16 char, par opposition à Chr avec le code Unicode complet.
- `characterCode` — La forme chaîne prend uniquement le premier UTF-16 de value, la chaîne vide sélectionne NUL. La forme numérique limite characterCode à la plage 0..65535 ; il s'agit d'un UTF-16 char, par opposition à Chr avec le code Unicode complet.

## Retour

String - count répétitions d'un char. La ligne "abc" répète uniquement "a", pas la totalité du texte. Pour un caractère Unicode complet en dehors de BMP, cette commande ne remplace pas Chr.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BasicString

Répète un caractère un nombre de fois spécifié. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicString`.

#### 2. BasicString

La méthode `BasicString` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicString`.

Résultat de la commande externe : String - count répétitions d'un char. La ligne "abc" répète uniquement "a", pas la totalité du texte. Pour un caractère Unicode complet en dehors de BMP, cette commande ne remplace pas Chr.


## Exemples

### ligne de démarcation

```vb
# ligne de démarcation
#
# Répète un caractère un nombre de fois spécifié.
#
# String - count répétitions d'un char. La ligne "abc" répète uniquement "a", pas la totalité du
# texte. Pour un caractère Unicode complet en dehors de BMP, cette commande ne remplace pas Chr.

SUB Main()
    # count=5, value="-".
    # Résultat attendu : chaîne -----. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- count=5, value="-".
- Résultat attendu : chaîne -----. result stocke le résultat de l'expression ; Print ne le montre que.

### Code de caractère numérique

```vb
# Code de caractère numérique
#
# Répète un caractère un nombre de fois spécifié.
#
# String - count répétitions d'un char. La ligne "abc" répète uniquement "a", pas la totalité du
# texte. Pour un caractère Unicode complet en dehors de BMP, cette commande ne remplace pas Chr.

SUB Main()
    # characterCode=65 signifie A, count=3.
    # Résultat attendu : chaîne AAA. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # characterCode=65 signifie A, count=3.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- characterCode=65 signifie A, count=3.
- Résultat attendu : chaîne AAA. result stocke le résultat de l'expression ; Print ne le montre que.

### Chaîne à plusieurs caractères

```vb
# Chaîne à plusieurs caractères
#
# Répète un caractère un nombre de fois spécifié.
#
# String - count répétitions d'un char. La ligne "abc" répète uniquement "a", pas la totalité du
# texte. Pour un caractère Unicode complet en dehors de BMP, cette commande ne remplace pas Chr.

SUB Main()
    # Seule la première unité UTF-16 de value est reprise.
    # Résultat attendu : chaîne aaa. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # Seule la première unité UTF-16 de value est reprise.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Seule la première unité UTF-16 de value est reprise.
- Résultat attendu : chaîne aaa. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
