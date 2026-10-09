# LTrim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Supprime les caractères d'espacement les plus à gauche.

## Syntaxe exacte

```text
LTrim(value:String) -> String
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

Supprime les caractères d'espacement les plus à gauche. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<string, string, int>)BasicInStr));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<int, string, string, int>)BasicInStr));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces dans le texte.


## Exemples

### Convertir du texte

```vb
# Convertir du texte
#
# Supprime les caractères d'espacement les plus à gauche.
#
# String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles
# invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces
# dans le texte.

SUB Main()
    # value contient le texte source affiché.
    # Résultat attendu : 'text  '. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # value contient le texte source affiché.
    VAR result = LTrim('  text  ')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- value contient le texte source affiché.
- Résultat attendu : 'text  '. result stocke le résultat de l'expression ; Print ne le montre que.

### Gérer une valeur vide

```vb
# Gérer une valeur vide
#
# Supprime les caractères d'espacement les plus à gauche.
#
# String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles
# invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces
# dans le texte.

SUB Main()
    # Une chaîne vide est acceptable.
    # Résultat attendu : chaîne vide. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # Une chaîne vide est acceptable.
    VAR result = LTrim('')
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
# Supprime les caractères d'espacement les plus à gauche.
#
# String - texte converti. Une ligne vide reste vide. Le changement de casse utilise les règles
# invariant Unicode ; Trim/LTrim/RTrim suppriment Unicode whitespace, en préservant les espaces
# dans le texte.

SUB Main()
    # Le résultat de la fonction est comparé à la chaîne attendue, y compris les espaces restants.
    # Résultat attendu : 1. result stocke le résultat de l'expression ; Print ne le montre que.

    # Le résultat de la fonction est comparé à la chaîne attendue, y compris les espaces restants.
    VAR result = LTrim('  text  ') = 'text  '
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le résultat de la fonction est comparé à la chaîne attendue, y compris les espaces restants.
- Résultat attendu : 1. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-LTrim) · [en](API-LTrim-en) · [uk](API-LTrim-uk) · [de](API-LTrim-de) · [fr](API-LTrim-fr) · [it](API-LTrim-it) · [es](API-LTrim-es) · [zh-tw](API-LTrim-zh-tw) · [ja](API-LTrim-ja) · [ko](API-LTrim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
