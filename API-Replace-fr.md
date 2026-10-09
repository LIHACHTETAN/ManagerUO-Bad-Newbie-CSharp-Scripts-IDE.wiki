# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Remplace toutes les occurrences exactes d'une sous-chaîne.

## Syntaxe exacte

```text
Replace(value:String, search:String, replacement:String) -> String
```

## Paramètres

- `value` — Texte source.
- `search` — Le texte non vide recherché ; le cas est pris en compte. Un search vide conserve la chaîne d'origine.
- `replacement` — Texte de remplacement ; une chaîne vide supprime les correspondances.

## Retour

String - texte intégral après remplacements ; s'il n'y a pas de correspondance, la chaîne d'origine. Le texte est renvoyé, pas le nombre de remplacements. Les nouvelles correspondances dans replacement ne sont plus remplacées.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BasicReplace

Remplace toutes les occurrences exactes d'une sous-chaîne. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicReplace`.

Résultat de la commande externe : String - texte intégral après remplacements ; s'il n'y a pas de correspondance, la chaîne d'origine. Le texte est renvoyé, pas le nombre de remplacements. Les nouvelles correspondances dans replacement ne sont plus remplacées.


## Exemples

### Remplacer les séparateurs

```vb
# Remplacer les séparateurs
#
# Remplace toutes les occurrences exactes d'une sous-chaîne.
#
# String - texte intégral après remplacements ; s'il n'y a pas de correspondance, la chaîne
# d'origine. Le texte est renvoyé, pas le nombre de remplacements. Les nouvelles correspondances
# dans replacement ne sont plus remplacées.

SUB Main()
    # value - liste ; search=","; replacement=";".
    # Résultat attendu : chaîne a;b;c. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # value - liste ; search=","; replacement=";".
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- value - liste ; search=","; replacement=";".
- Résultat attendu : chaîne a;b;c. result stocke le résultat de l'expression ; Print ne le montre que.

### Supprimer les espaces

```vb
# Supprimer les espaces
#
# Remplace toutes les occurrences exactes d'une sous-chaîne.
#
# String - texte intégral après remplacements ; s'il n'y a pas de correspondance, la chaîne
# d'origine. Le texte est renvoyé, pas le nombre de remplacements. Les nouvelles correspondances
# dans replacement ne sont plus remplacées.

SUB Main()
    # Chaque espace normal est remplacé par une chaîne vide.
    # Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # Chaque espace normal est remplacé par une chaîne vide.
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque espace normal est remplacé par une chaîne vide.
- Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre que.

### La recherche vide est sûre

```vb
# La recherche vide est sûre
#
# Remplace toutes les occurrences exactes d'une sous-chaîne.
#
# String - texte intégral après remplacements ; s'il n'y a pas de correspondance, la chaîne
# d'origine. Le texte est renvoyé, pas le nombre de remplacements. Les nouvelles correspondances
# dans replacement ne sont plus remplacées.

SUB Main()
    # Un search vide n'insère pas x entre les caractères.
    # Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # Un search vide n'insère pas x entre les caractères.
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Un search vide n'insère pas x entre les caractères.
- Résultat attendu : chaîne abc. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
