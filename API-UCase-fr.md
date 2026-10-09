# UCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Convertit les lettres en majuscules.

## Syntaxe exacte

```text
UCase(value:String) -> String
```

## Paramètres

- `value` — Chaîne source ; la variable d'origine n'est pas modifiée.

## Retour

String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces dans le texte.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Register

Convertit les lettres en majuscules. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces dans le texte.


## Exemples

### Convertir du texte

```vb
# Convertir du texte
#
# Convertit les lettres en majuscules.
#
# String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles
# invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces
# dans le texte.

SUB Main()
    # value contient le texte source affiché.
    # Résultat attendu : 'ABC'. result stocke le résultat de l'expression ; Print ne le montre que.

    # value contient le texte source affiché.
    VAR result = UCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- value contient le texte source affiché.
- Résultat attendu : 'ABC'. result stocke le résultat de l'expression ; Print ne le montre que.

### Gérer une valeur vide

```vb
# Gérer une valeur vide
#
# Convertit les lettres en majuscules.
#
# String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles
# invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces
# dans le texte.

SUB Main()
    # Une chaîne vide est acceptable.
    # Résultat attendu : chaîne vide. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # Une chaîne vide est acceptable.
    VAR result = UCase('')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Une chaîne vide est acceptable.
- Résultat attendu : chaîne vide. result stocke le résultat de l'expression ; Print ne le montre que.

### Vérifier sans changer la variable d'origine

```vb
# Vérifier sans changer la variable d'origine
#
# Convertit les lettres en majuscules.
#
# String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles
# invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces
# dans le texte.

SUB Main()
    # Le résultat de la fonction est comparé à la chaîne attendue, y compris les espaces restants.
    # Résultat attendu : 1. result stocke le résultat de l'expression ; Print ne le montre que.

    # Le résultat de la fonction est comparé à la chaîne attendue, y compris les espaces restants.
    VAR result = UCase('AbC') = 'ABC'
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le résultat de la fonction est comparé à la chaîne attendue, y compris les espaces restants.
- Résultat attendu : 1. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-UCase) · [en](API-UCase-en) · [uk](API-UCase-uk) · [de](API-UCase-de) · [fr](API-UCase-fr) · [it](API-UCase-it) · [es](API-UCase-es) · [zh-tw](API-UCase-zh-tw) · [ja](API-UCase-ja) · [ko](API-UCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
