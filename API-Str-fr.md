# str

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Str(value) formate une valeur scalaire Basic en texte.

## Syntaxe exacte

```text
str(value:Decimal) -> String
str(value:Integer) -> String
str(value:String) -> String
```

## Paramètres

- `value` — Un Integer, Decimal ou String obligatoire. La surcharge dépend du type réel. Array, Object et Unit n’ont aucune surcharge Str correspondante.

## Retour

String: texte numérique invariant ou String d’origine inchangée. Aucun espace initial pour les nombres positifs. Aucun paramètre de précision.

## Comportement

- Calcul local sans requête au jeu. Omettre l’argument est une erreur. Les attributs utilisent UO.Int()/UO.Str(), pas Int()/Str(). Int appelle BasicDouble puis Math.Floor; Str choisit InternalSubrutines.Str selon le type et formate sans dépendre de la langue.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Str

Str(value) convertit la valeur scalaire Basic en texte. Les deux fonctions sont évaluées localement sans référence au jeu. L'absence d'argument est une erreur. Int() et Str() ne lisent pas les caractéristiques : UO.Int() et UO.Str() sont utilisées pour cela. Int passe par BasicDouble et Math.Floor ; Str sélectionne le InternalSubrutines.Str correspondant avec un formatage indépendant de la langue.

```csharp
public int Str() => bridge.Strength;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Str`.

Résultat de la commande externe : String : texte numérique dans un format indépendant de la langue ou String original sans modifications. Il n'y a pas d'espace ajouté avant un nombre positif. Il n'y a pas de paramètre pour le nombre de caractères.


## Exemples

### Str — 1

```vb
# Str — 1
#
# Str(value) formate une valeur scalaire Basic en texte.
#
# String: texte numérique invariant ou String d’origine inchangée. Aucun espace initial pour les
# nombres positifs. Aucun paramètre de précision.

SUB Main()
    # value=42 est Integer. Str produit "42" sans espace initial; Main renvoie cette String.

    RETURN Str(42)
END SUB
```

**Explication des paramètres et du déroulement:**

- value=42 est Integer. Str produit "42" sans espace initial; Main renvoie cette String.

### Str — 2

```vb
# Str — 2
#
# Str(value) formate une valeur scalaire Basic en texte.
#
# String: texte numérique invariant ou String d’origine inchangée. Aucun espace initial pour les
# nombres positifs. Aucun paramètre de précision.

SUB Main()
    # amount=-12.5 est Decimal. Str mémorise "-12.5" dans text avec un point dans toutes les
    # langues. Main renvoie text; amount reste numérique.

    VAR amount = -12.5
    VAR text = Str(amount)
    RETURN text
END SUB
```

**Explication des paramètres et du déroulement:**

- amount=-12.5 est Decimal. Str mémorise "-12.5" dans text avec un point dans toutes les langues. Main renvoie text; amount reste numérique.

### Str — 3

```vb
# Str — 3
#
# Str(value) formate une valeur scalaire Basic en texte.
#
# String: texte numérique invariant ou String d’origine inchangée. Aucun espace initial pour les
# nombres positifs. Aucun paramètre de précision.

SUB Main()
    # ItemLabel reçoit name="ore", count=3. Str(name) conserve le nom et Str(count) produit "3". Le
    # helper joint les textes avec " x"; Main renvoie "ore x3".

    RETURN ItemLabel("ore",3)
END SUB

SUB ItemLabel(name,count)
    RETURN Str(name) + " x" + Str(count)
END SUB
```

**Explication des paramètres et du déroulement:**

- ItemLabel reçoit name="ore", count=3. Str(name) conserve le nom et Str(count) produit "3". Le helper joint les textes avec " x"; Main renvoie "ore x3".

---

[ru](API-Str) · [en](API-Str-en) · [uk](API-Str-uk) · [de](API-Str-de) · [fr](API-Str-fr) · [it](API-Str-it) · [es](API-Str-es) · [zh-tw](API-Str-zh-tw) · [ja](API-Str-ja) · [ko](API-Str-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
