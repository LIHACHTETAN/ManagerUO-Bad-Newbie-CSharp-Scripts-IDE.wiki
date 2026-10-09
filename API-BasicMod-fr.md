# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Calcule le reste d'une division entière. BASIC utilise également l'opérateur Mod.

## Syntaxe exacte

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Paramètres

- `numerator` — L'entier signé int32 est le dividende.
- `denominator` — L'entier signé int32 est un diviseur. Zéro provoque une erreur BASIC Mod cannot divide by zero.

## Retour

Integer - reste. Le signe du reste non nul coïncide avec le signe du dividende. Le diviseur -1 donne 0, incluant le minimum int32.

## Comportement

- Il est calculé localement, sans attendre la réponse du serveur.
- Decimal est stocké sous le nom double dans ce langage : il peut y avoir une erreur arithmétique binaire. Il ne s'agit pas d'un type financier décimal .NET decimal.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. BasicMod

Calcule le reste d'une division entière. BASIC utilise également l'opérateur Mod. Les branches d'erreur lancent NativeSubrutineException : les conditions sont données dans le code. Il est calculé localement, sans attendre la réponse du serveur. Decimal est stocké sous le nom double dans ce langage : il peut y avoir une erreur arithmétique binaire. Il ne s'agit pas d'un type financier décimal .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; fonction `BasicMod`.

Résultat de la commande externe : Integer - reste. Le signe du reste non nul coïncide avec le signe du dividende. Le diviseur -1 donne 0, incluant le minimum int32.


## Exemples

### Reste de la division

```vb
# Reste de la division
#
# Calcule le reste d'une division entière. BASIC utilise également l'opérateur Mod.
#
# Integer - reste. Le signe du reste non nul coïncide avec le signe du dividende. Le diviseur -1
# donne 0, incluant le minimum int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Résultat attendu : 2. value stocke la valeur renvoyée ; Print ne le produit que.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- numerator=17, denominator=5: 17=3*5+2.
- Résultat attendu : 2. value stocke la valeur renvoyée ; Print ne le produit que.

### Dividende négatif

```vb
# Dividende négatif
#
# Calcule le reste d'une division entière. BASIC utilise également l'opérateur Mod.
#
# Integer - reste. Le signe du reste non nul coïncide avec le signe du dividende. Le diviseur -1
# donne 0, incluant le minimum int32.

SUB Main()
    # numerator=-17, denominator=5. C'est un reste, et pas toujours positif modulo.
    # Résultat attendu : -2. value stocke la valeur renvoyée ; Print ne le produit que.

    # numerator=-17, denominator=5. C'est un reste, et pas toujours positif modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Explication des paramètres et du déroulement:**

- numerator=-17, denominator=5. C'est un reste, et pas toujours positif modulo.
- Résultat attendu : -2. value stocke la valeur renvoyée ; Print ne le produit que.

### Effectuer l'action une fois tous les cinq cycles

```vb
# Effectuer l'action une fois tous les cinq cycles
#
# Calcule le reste d'une division entière. BASIC utilise également l'opérateur Mod.
#
# Integer - reste. Le signe du reste non nul coïncide avec le signe du dividende. Le diviseur -1
# donne 0, incluant le minimum int32.

SUB Main()
    # numerator=i - numéro d'itération, denominator=5 - période.
    # Des messages s'affichent lorsque i=5 et i=10. La boucle est finie et ne bouge rien dans le
    # jeu.

    # numerator=i - numéro d'itération, denominator=5 - période.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- numerator=i - numéro d'itération, denominator=5 - période.
- Des messages s'affichent lorsque i=5 et i=10. La boucle est finie et ne bouge rien dans le jeu.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
