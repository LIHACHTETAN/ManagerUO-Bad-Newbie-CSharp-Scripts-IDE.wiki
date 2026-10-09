# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Crée une chaîne à partir d'espaces réguliers.

## Syntaxe exacte

```text
Space(count:Integer) -> String
```

## Paramètres

- `count` — Nombre d'espaces U+0020. <=0 donne une chaîne vide. Des valeurs plus élevées nécessitent une quantité de mémoire appropriée.

## Retour

String à partir des espaces count, ou une chaîne vide avec count<=0. Il ne s’agit pas d’une pause dans l’exécution.

## Comportement

- S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis.
- Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Register

Crée une chaîne à partir d'espaces réguliers. S'exécute localement et n'accède pas au serveur de jeu. La chaîne d'origine ne change pas : le résultat doit être sauvegardé ou transmis. Les positions et les longueurs des lignes sont comptées en unités de UTF-16. Un symbole en dehors de BMP, tel que emoji, occupe deux unités. Il ne s'agit pas du nombre d'octets UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : String à partir des espaces count, ou une ligne vide avec count<=0. Il ne s’agit pas d’une pause dans l’exécution.


## Exemples

### Diviser les signatures

```vb
# Diviser les signatures
#
# Crée une chaîne à partir d'espaces réguliers.
#
# String à partir des espaces count, ou une chaîne vide avec count<=0. Il ne s’agit pas d’une
# pause dans l’exécution.

SUB Main()
    # count=3 insère trois espaces entre A et B.
    # Résultat attendu : chaîne A B. result stocke le résultat de l'expression ; Print ne le montre
    # que.

    # count=3 insère trois espaces entre A et B.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- count=3 insère trois espaces entre A et B.
- Résultat attendu : chaîne A B. result stocke le résultat de l'expression ; Print ne le montre que.

### Vérifier la longueur

```vb
# Vérifier la longueur
#
# Crée une chaîne à partir d'espaces réguliers.
#
# String à partir des espaces count, ou une chaîne vide avec count<=0. Il ne s’agit pas d’une
# pause dans l’exécution.

SUB Main()
    # Cinq espaces occupent cinq unités UTF-16.
    # Résultat attendu : 5. result stocke le résultat de l'expression ; Print ne le montre que.

    # Cinq espaces occupent cinq unités UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Cinq espaces occupent cinq unités UTF-16.
- Résultat attendu : 5. result stocke le résultat de l'expression ; Print ne le montre que.

### Quantité nulle

```vb
# Quantité nulle
#
# Crée une chaîne à partir d'espaces réguliers.
#
# String à partir des espaces count, ou une chaîne vide avec count<=0. Il ne s’agit pas d’une
# pause dans l’exécution.

SUB Main()
    # Zero crée une chaîne vide.
    # Résultat attendu : 0. result stocke le résultat de l'expression ; Print ne le montre que.

    # Zero crée une chaîne vide.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- Zero crée une chaîne vide.
- Résultat attendu : 0. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
