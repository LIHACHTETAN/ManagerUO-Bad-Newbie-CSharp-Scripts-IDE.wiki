# UO.FixTalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Imprime un avis indiquant que le correctif client natif hérité FixTalk n'est plus requis ClassicUO.

## Syntaxe exacte

```text
UO.FixTalk() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- La branche ExecuteLegacyManualAlias appelle uniquement SystemMessage. Il ne corrige pas le mouvement, la parole, les conteneurs ou le protocole réseau.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteLegacyManualAlias

Imprime un avis indiquant que le correctif client natif hérité FixTalk n'est plus requis ClassicUO. La branche ExecuteLegacyManualAlias appelle uniquement SystemMessage. Il ne corrige pas le mouvement, la parole, les conteneurs ou le protocole réseau.

```csharp
case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Avis de compatibilité

```vb
# Avis de compatibilité
#
# Imprime un avis indiquant que le correctif client natif hérité FixTalk n'est plus requis
# ClassicUO.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Le message décrit le manque de besoin de l'ancien correctif.

    # Le message décrit le manque de besoin de l'ancien correctif.
    UO.FixTalk()
END SUB
```

**Explication des paramètres et du déroulement:**

- Le message décrit le manque de besoin de l'ancien correctif.

### Procédure d'appel

```vb
# Procédure d'appel
#
# Imprime un avis indiquant que le correctif client natif hérité FixTalk n'est plus requis
# ClassicUO.
#
# Unit - Il n'y a pas de valeur de retour.

SUB CompatibilityNotice()
    # Un appel compatible imprime uniquement un message.
    UO.FixTalk()
END SUB

SUB Main()
    # La procédure de compatibilité ne change pas le monde du jeu.

    CompatibilityNotice()
END SUB
```

**Explication des paramètres et du déroulement:**

- La procédure de compatibilité ne change pas le monde du jeu.

### Suite du scénario

```vb
# Suite du scénario
#
# Imprime un avis indiquant que le correctif client natif hérité FixTalk n'est plus requis
# ClassicUO.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Après le message de diagnostic, l'exécution continue.

    # Après le message de diagnostic, l'exécution continue.
    UO.FixTalk()
    UO.Print('continued')
END SUB
```

**Explication des paramètres et du déroulement:**

- Après le message de diagnostic, l'exécution continue.

---

[ru](API-UO-FixTalk) · [en](API-UO-FixTalk-en) · [uk](API-UO-FixTalk-uk) · [de](API-UO-FixTalk-de) · [fr](API-UO-FixTalk-fr) · [it](API-UO-FixTalk-it) · [es](API-UO-FixTalk-es) · [zh-tw](API-UO-FixTalk-zh-tw) · [ja](API-UO-FixTalk-ja) · [ko](API-UO-FixTalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
