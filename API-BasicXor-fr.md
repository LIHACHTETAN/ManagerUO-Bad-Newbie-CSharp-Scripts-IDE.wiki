# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

OU exclusif logique de deux conditions numériques. Ce n'est pas un masque XOR au niveau du bit.

## Syntaxe exacte

```text
BasicXor(left:Any, right:Any) -> Integer
```

## Paramètres

- `left` — Le nombre Integer/Decimal ou une chaîne numérique avec un point et un exposant facultatif, tel que "-1.25e2". La conversion est indépendante de la langue de l'interface. La chaîne non reconnue, Unit, Array et Object, est convertie en 0. Pour la saisie de l'utilisateur, vérifiez d'abord IsNumeric.
- `right` — Le nombre Integer/Decimal ou une chaîne numérique avec un point et un exposant facultatif, tel que "-1.25e2". La conversion est indépendante de la langue de l'interface. La chaîne non reconnue, Unit, Array et Object, est convertie en 0. Pour la saisie de l'utilisateur, vérifiez d'abord IsNumeric.

## Retour

Integer 1 lorsqu'exactement l'un des deux arguments convertis est différent de zéro. Dans d'autres cas 0. BasicXor(2,4)=0 : les deux arguments sont vrais, le résultat au niveau du bit 6 n'est pas ici.

## Comportement

- Il est calculé localement, sans attendre la réponse du serveur.
- Decimal est stocké sous le nom double dans ce langage : il peut y avoir une erreur arithmétique binaire. Il ne s'agit pas d'un type financier décimal .NET decimal.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BasicXor

OU exclusif logique de deux conditions numériques. Ce n'est pas un masque XOR au niveau du bit. Il est calculé localement, sans attendre la réponse du serveur. Decimal est stocké sous le nom double dans ce langage : il peut y avoir une erreur arithmétique binaire. Il ne s'agit pas d'un type financier décimal .NET decimal.

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicXor`.

Le résultat de la commande externe est : Integer 1 lorsqu'exactement un des deux arguments convertis est non nul. Dans d'autres cas 0. BasicXor(2,4)=0 : les deux arguments sont vrais, le résultat au niveau du bit 6 n'est pas ici.


## Exemples

### Une vraie condition

```vb
# Une vraie condition
#
# OU exclusif logique de deux conditions numériques. Ce n'est pas un masque XOR au niveau du
# bit.
#
# Integer 1 lorsqu'exactement l'un des deux arguments convertis est différent de zéro. Dans
# d'autres cas 0. BasicXor(2,4)=0 : les deux arguments sont vrais, le résultat au niveau du bit
# 6 n'est pas ici.

SUB Main()
    # left=1 est vrai, right=0 est faux.
    # Résultat attendu : 1. value stocke la valeur renvoyée ; Print ne le produit que.

    # left=1 est vrai, right=0 est faux.
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- left=1 est vrai, right=0 est faux.
- Résultat attendu : 1. value stocke la valeur renvoyée ; Print ne le produit que.

### Deux nombres non nuls

```vb
# Deux nombres non nuls
#
# OU exclusif logique de deux conditions numériques. Ce n'est pas un masque XOR au niveau du
# bit.
#
# Integer 1 lorsqu'exactement l'un des deux arguments convertis est différent de zéro. Dans
# d'autres cas 0. BasicXor(2,4)=0 : les deux arguments sont vrais, le résultat au niveau du bit
# 6 n'est pas ici.

SUB Main()
    # Les deux valeurs sont considérées comme vraies.
    # Résultat attendu : 0. value stocke la valeur renvoyée ; Print ne le produit que.

    # Les deux valeurs sont considérées comme vraies.
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux valeurs sont considérées comme vraies.
- Résultat attendu : 0. value stocke la valeur renvoyée ; Print ne le produit que.

### Autoriser exactement un mode

```vb
# Autoriser exactement un mode
#
# OU exclusif logique de deux conditions numériques. Ce n'est pas un masque XOR au niveau du
# bit.
#
# Integer 1 lorsqu'exactement l'un des deux arguments convertis est différent de zéro. Dans
# d'autres cas 0. BasicXor(2,4)=0 : les deux arguments sont vrais, le résultat au niveau du bit
# 6 n'est pas ici.

SUB Main()
    # left=buyMode et right=sellMode sont des indicateurs de script.
    # Les deux 0 ou les deux non nuls tombent dans ELSE ; la fonction ne déclenche pas d'achat ou de
    # vente.

    # left=buyMode et right=sellMode sont des indicateurs de script.
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- left=buyMode et right=sellMode sont des indicateurs de script.
- Les deux 0 ou les deux non nuls tombent dans ELSE ; la fonction ne déclenche pas d'achat ou de vente.

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
