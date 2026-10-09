# UO.FindItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le serial du premier objet de la dernière recherche.

## Syntaxe exacte

```text
UO.FindItem() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer — serial/ID du premier objet, ou 0 sans résultat. Ce n’est pas un graphic/type. Contrairement à FindType, la valeur est numérique et non une chaîne hexadécimale.

## Comportement

- FindType avec 1–5 arguments, FindTypeEx et Count/CountEx/CountGround remplacent les résultats de ce script. Une recherche sans correspondance vide cet instantané. Conserver les valeurs utiles avant une nouvelle recherche.
- Ces lectures ne recherchent rien, n’ouvrent aucun conteneur, ne déplacent rien et n’envoient aucun paquet. Elles utilisent les données du client. FindCount(id) ne nécessite aucune recherche préalable et ne la modifie pas.
- FindItem/FindCount()/FindFullQuantity sont des instantanés. FindQuantity et FindCount(id) lisent la quantité actuelle ; l’objet peut changer ou disparaître après la recherche.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit serial du premier résultat de la dernière recherche régulière. Les données appartiennent à la dernière recherche normale de ce script. FindType avec les arguments 1 – 5, FindTypeEx, Count/CountEx/CountGround remplacent les résultats. Les commandes avancées de caractères filtrés ne sont pas nécessaires pour modifier cet instantané. Une nouvelle recherche sans correspondance réinitialise FindItem, FindCount et FindFullQuantity et efface GetFoundItems. La lecture d’un résultat ne déclenche pas à elle seule une nouvelle recherche.

```csharp
case "finditem": return new InjectionValue(bridge.FindItem);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : Integer - serial/ID du premier objet trouvé, 0 s'il n'y a pas de résultat. Il s'agit du serial numérique, tandis que FindType renvoie la chaîne hex ou la chaîne vide. Ne renvoie pas type.


## Exemples

### Lire une recherche d’or

```vb
# Lire une recherche d’or
#
# Lit le serial du premier objet de la dernière recherche.
#
# Integer — serial/ID du premier objet, ou 0 sans résultat. Ce n’est pas un graphic/type.
# Contrairement à FindType, la valeur est numérique et non une chaîne hexadécimale.

SUB Main()
    # type=0x0EED désigne l’or ; color=-1 accepte toute teinte ; backpack sélectionne le contenu
    # direct avec cette forme de FindType. value conserve le résultat ; STR l’affiche.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindItem()
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- type=0x0EED désigne l’or ; color=-1 accepte toute teinte ; backpack sélectionne le contenu direct avec cette forme de FindType. value conserve le résultat ; STR l’affiche.

### Comparer objets, pile et total

```vb
# Comparer objets, pile et total
#
# Lit le serial du premier objet de la dernière recherche.
#
# Integer — serial/ID du premier objet, ou 0 sans résultat. Ce n’est pas un graphic/type.
# Contrairement à FindType, la valeur est numérique et non une chaîne hexadécimale.

SUB Main()
    # Les quatre lectures suivent la même recherche. Deux piles de 50 : objets=2, première pile=50,
    # total=100. FindItem est l’ID unique de la première pile, pas son type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les quatre lectures suivent la même recherche. Deux piles de 50 : objets=2, première pile=50, total=100. FindItem est l’ID unique de la première pile, pas son type.

### Conserver une valeur avant de rechercher

```vb
# Conserver une valeur avant de rechercher
#
# Lit le serial du premier objet de la dernière recherche.
#
# Integer — serial/ID du premier objet, ou 0 sans résultat. Ce n’est pas un graphic/type.
# Contrairement à FindType, la valeur est numérique et non une chaîne hexadécimale.

SUB Main()
    # Le premier type est l’or ; 0x0F7A désigne un autre réactif. Le second FindType remplace
    # l’instantané. saved garde la valeur précédente ; la dernière lecture utilise le nouveau
    # résultat.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindItem()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindItem()))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le premier type est l’or ; 0x0F7A désigne un autre réactif. Le second FindType remplace l’instantané. saved garde la valeur précédente ; la dernière lecture utilise le nouveau résultat.

---

[ru](API-UO-FindItem) · [en](API-UO-FindItem-en) · [uk](API-UO-FindItem-uk) · [de](API-UO-FindItem-de) · [fr](API-UO-FindItem-fr) · [it](API-UO-FindItem-it) · [es](API-UO-FindItem-es) · [zh-tw](API-UO-FindItem-zh-tw) · [ja](API-UO-FindItem-ja) · [ko](API-UO-FindItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
