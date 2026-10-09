# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Convertit la valeur du script en texte.

## Syntaxe exacte

```text
CStr(value:Any) -> String
```

## Paramètres

- `value` — Toute valeur de BASIC : nombre, String, Array, Object ou Unit.

## Retour

String : les nombres sont formatés quelle que soit la langue Windows, avec un point aux fractions ; la ligne est enregistrée. Array relie le texte des éléments avec le symbole |, Object donne le nom du type d'objet, Unit donne le texte <unit>. Il s'agit d'une représentation de sortie, pas d'une sérialisation réversible de tableaux.

## Comportement

- Le formatage des nombres est indépendant de la localisation. Pour un hex explicite sans préfixe, utilisez Hex.
- Séparateur | à l'intérieur des éléments du tableau n'est pas échappé. Pour stocker des données structurées, utilisez des champs explicites plutôt que d'analyser CStr(Array).
- Un tableau circulaire (se contenant directement ou indirectement) et une imbrication de plus de niveaux 256 provoquent une erreur de script. Le même tableau imbriqué avec deux éléments indépendants est acceptable.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Register

Convertit la valeur du script en texte. Le formatage des nombres est indépendant de la localisation. Pour un hex explicite sans préfixe, utilisez Hex. Séparateur | à l'intérieur des éléments du tableau n'est pas échappé. Pour stocker des données structurées, utilisez des champs explicites plutôt que d'analyser CStr(Array). Un tableau circulaire (se contenant directement ou indirectement) et une imbrication de plus de niveaux 256 provoquent une erreur de script. Le même tableau imbriqué avec deux éléments indépendants est acceptable.

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Register`.

Résultat de la commande externe : String : les nombres sont formatés quelle que soit la langue Windows, avec un point au niveau des fractions ; la ligne est enregistrée. Array relie le texte des éléments avec le symbole |, Object donne le nom du type d'objet, Unit donne le texte <unit>. Il s'agit d'une représentation de sortie, pas d'une sérialisation réversible de tableaux.


## Exemples

### Nombre fractionnaire dans n'importe quelle langue d'interface

```vb
# Nombre fractionnaire dans n'importe quelle langue d'interface
#
# Convertit la valeur du script en texte.
#
# String : les nombres sont formatés quelle que soit la langue Windows, avec un point aux
# fractions ; la ligne est enregistrée. Array relie le texte des éléments avec le symbole |,
# Object donne le nom du type d'objet, Unit donne le texte <unit>. Il s'agit d'une
# représentation de sortie, pas d'une sérialisation réversible de tableaux.

SUB Main()
    # value - Decimal. Le séparateur décimal est toujours un point.
    # Résultat attendu : chaîne -1.25. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # value - Decimal. Le séparateur décimal est toujours un point.
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- value - Decimal. Le séparateur décimal est toujours un point.
- Résultat attendu : chaîne -1.25. result stocke le résultat de l'expression ; Print ne le montre que.

### Composer un message avec un numéro

```vb
# Composer un message avec un numéro
#
# Convertit la valeur du script en texte.
#
# String : les nombres sont formatés quelle que soit la langue Windows, avec un point aux
# fractions ; la ligne est enregistrée. Array relie le texte des éléments avec le symbole |,
# Object donne le nom du type d'objet, Unit donne le texte <unit>. Il s'agit d'une
# représentation de sortie, pas d'une sérialisation réversible de tableaux.

SUB Main()
    # CStr convertit Integer pour se connecter à la signature.
    # Résultat attendu : chaîne Amount : 50. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # CStr convertit Integer pour se connecter à la signature.
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- CStr convertit Integer pour se connecter à la signature.
- Résultat attendu : chaîne Amount : 50. result stocke le résultat de l'expression ; Print ne le montre que.

### Enregistrez la chaîne sans l'analyser à nouveau

```vb
# Enregistrez la chaîne sans l'analyser à nouveau
#
# Convertit la valeur du script en texte.
#
# String : les nombres sont formatés quelle que soit la langue Windows, avec un point aux
# fractions ; la ligne est enregistrée. Array relie le texte des éléments avec le symbole |,
# Object donne le nom du type d'objet, Unit donne le texte <unit>. Il s'agit d'une
# représentation de sortie, pas d'une sérialisation réversible de tableaux.

SUB Main()
    # L'entrée est déjà String : hex n'est pas converti en décimal.
    # Résultat attendu : chaîne 0x0EED. result stocke le résultat de l'expression ; Print ne le
    # montre que.

    # L'entrée est déjà String : hex n'est pas converti en décimal.
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**Explication des paramètres et du déroulement:**

- L'entrée est déjà String : hex n'est pas converti en décimal.
- Résultat attendu : chaîne 0x0EED. result stocke le résultat de l'expression ; Print ne le montre que.

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
