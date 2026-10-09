# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en fonction des types d'arguments.

## Syntaxe exacte

```text
contains(collection:Any, flag:Any) -> Integer
```

## Paramètres

- `collection` — Integer pour un masque de bits, String pour une sous-chaîne ou Array pour un élément.
- `flag` — Masque Integer, sous-chaîne String ou valeur de tableau souhaitée, respectivement.

## Retour

Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par identité de référence. Exception - Structure : les valeurs du même type déclaré avec des champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La recherche ne traverse pas les tableaux imbriqués.

## Comportement

- Comparer des éléments externes ne change pas la collection. Integer 1 est égal à Decimal 1.0, mais la chaîne "1" ne leur est pas égale.
- Pour comparer le contenu de deux tableaux différents, parcourez explicitement leurs éléments ; la même forme Array ne signifie pas égalité.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. Contains

Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en fonction des types d'arguments. Comparer des éléments externes ne change pas la collection. Integer 1 est égal à Decimal 1.0, mais la chaîne "1" ne leur est pas égale. Pour comparer le contenu de deux tableaux différents, parcourez explicitement leurs éléments ; la même apparence Array ne signifie pas l'égalité.

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `Contains`.

Résultat de la commande externe : Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par identité de référence. Exception - Structure : les valeurs du même type déclaré avec des champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La recherche ne traverse pas les tableaux imbriqués.


## Exemples

### Élément de la liste de contrôle

```vb
# Élément de la liste de contrôle
#
# Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en
# fonction des types d'arguments.
#
# Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection
# AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la
# sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par
# identité de référence. Exception - Structure : les valeurs du même type déclaré avec des
# champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La
# recherche ne traverse pas les tableaux imbriqués.

SUB Main()
    # DIM values(1) crée deux éléments. Le premier argument de la commande est Array, le second est
    # le nombre 20.
    # Une correspondance au niveau externe donne 1 ; l'index de l'élément n'est pas renvoyé.

    # DIM values(1) crée deux éléments. Le premier argument de la commande est Array, le second est le nombre 20.
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- DIM values(1) crée deux éléments. Le premier argument de la commande est Array, le second est le nombre 20.
- Une correspondance au niveau externe donne 1 ; l'index de l'élément n'est pas renvoyé.

### Ne confondez pas le texte numérique avec les chiffres

```vb
# Ne confondez pas le texte numérique avec les chiffres
#
# Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en
# fonction des types d'arguments.
#
# Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection
# AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la
# sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par
# identité de référence. Exception - Structure : les valeurs du même type déclaré avec des
# champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La
# recherche ne traverse pas les tableaux imbriqués.

SUB Main()
    # DIM values(0) crée un élément. La chaîne de recherche "10" diffère en apparence de Integer 10.
    # Résultat 0 ; La commande n'exécute pas le val implicite sur les chaînes.

    # DIM values(0) crée un élément. La chaîne de recherche "10" diffère en apparence de Integer 10.
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**Explication des paramètres et du déroulement:**

- DIM values(0) crée un élément. La chaîne de recherche "10" diffère en apparence de Integer 10.
- Résultat 0 ; La commande n'exécute pas le val implicite sur les chaînes.

### Vérifier la référence au tableau imbriqué

```vb
# Vérifier la référence au tableau imbriqué
#
# Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en
# fonction des types d'arguments.
#
# Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection
# AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la
# sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par
# identité de référence. Exception - Structure : les valeurs du même type déclaré avec des
# champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La
# recherche ne traverse pas les tableaux imbriqués.

SUB Main()
    # outer[0] contient le même tableau child ; les deux DIM définissent un seul index 0.
    # Résultat 1. Un autre tableau créé séparément avec les mêmes numéros donnerait 0.

    # outer[0] contient le même tableau child ; les deux DIM définissent un seul index 0.
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**Explication des paramètres et du déroulement:**

- outer[0] contient le même tableau child ; les deux DIM définissent un seul index 0.
- Résultat 1. Un autre tableau créé séparément avec les mêmes numéros donnerait 0.

### Vérifier le jeu de bits

```vb
# Vérifier le jeu de bits
#
# Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en
# fonction des types d'arguments.
#
# Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection
# AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la
# sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par
# identité de référence. Exception - Structure : les valeurs du même type déclaré avec des
# champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La
# recherche ne traverse pas les tableaux imbriqués.

SUB Main()
    # 7 a les bits 1, 2, 4 ; le masque 3 nécessite les bits 1 et 2 en même temps.
    # Résultat 1. Ce n’est pas un AND logique de deux vrais nombres.

    # 7 a les bits 1, 2, 4 ; le masque 3 nécessite les bits 1 et 2 en même temps.
    UO.Print(STR(contains(7, 3)))
END SUB
```

**Explication des paramètres et du déroulement:**

- 7 a les bits 1, 2, 4 ; le masque 3 nécessite les bits 1 et 2 en même temps.
- Résultat 1. Ce n’est pas un AND logique de deux vrais nombres.

### Rechercher une partie d'une chaîne

```vb
# Rechercher une partie d'une chaîne
#
# Vérifie la présence de tous les bits d'un élément de masque, de sous-chaîne ou de tableau en
# fonction des types d'arguments.
#
# Integer Boolean : 1 - la condition est remplie, 0 - non. Pour la paire Integer, (collection
# AND mask)=mask est coché, donc le masque nul donne toujours 1. Pour les chaînes, la
# sous-chaîne vide correspond. Le Array imbriqué et le Object de référence sont comparés par
# identité de référence. Exception - Structure : les valeurs du même type déclaré avec des
# champs égaux sont égales ; les champs Array/Object conservent leurs règles de comparaison. La
# recherche ne traverse pas les tableaux imbriqués.

SUB Main()
    # Les deux arguments sont String, donc la sous-chaîne exacte est recherchée.
    # Résultat 1 ; la recherche est sensible à la casse et ne renvoie pas de position.

    # Les deux arguments sont String, donc la sous-chaîne exacte est recherchée.
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux arguments sont String, donc la sous-chaîne exacte est recherchée.
- Résultat 1 ; la recherche est sensible à la casse et ne renvoie pas de position.

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
