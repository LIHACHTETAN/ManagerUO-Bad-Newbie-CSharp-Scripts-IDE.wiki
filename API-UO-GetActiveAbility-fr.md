# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom de la capacité de combat activée de votre personnage.

## Syntaxe exacte

```text
UO.GetActiveAbility() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si aucune capacité n'est activée ou si un personnage est manquant. Il ne s'agit pas de capacités Integer, 0, ni de capacités ID, ni d'une confirmation d'un coup réussi.

## Comportement

- Les drapeaux PrimaryAbility/SecondaryAbility du caractère actuel sont lus. Si les deux sont actifs, la capacité principale est choisie. L'indicateur d'activité est supprimé du numéro avant la recherche du nom.
- Les données sont lues localement ; getter lui-même n'active pas la capacité et ne consomme pas de mana. Après l'attaque, le serveur peut supprimer l'activation.
- Répertoire principal : 

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit le nom de la capacité de combat activée de votre personnage. A ce stade, les `GetActiveAbility` sont appelés. Les drapeaux PrimaryAbility/SecondaryAbility du caractère actuel sont lus. Si les deux sont actifs, la capacité principale est choisie. L'indicateur d'activité est supprimé du numéro avant la recherche du nom. Les données sont lues localement ; getter lui-même n'active pas la capacité et ne consomme pas de mana. Après l'attaque, le serveur peut supprimer l'activation. Répertoire principal : 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

La méthode `GetActiveAbility` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetActiveAbility`.

Résumé de la commande externe : String est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si aucune capacité n'est activée ou si un personnage est manquant. Il ne s'agit pas de capacités Integer, 0, ni de capacités ID, ni d'une confirmation d'un coup réussi.


## Exemples

### Montrer une capacité active

```vb
# Montrer une capacité active
#
# Lit le nom de la capacité de combat activée de votre personnage.
#
# String est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si
# aucune capacité n'est activée ou si un personnage est manquant. Il ne s'agit pas de capacités
# Integer, 0, ni de capacités ID, ni d'une confirmation d'un coup réussi.

SUB Main()
    # Il n’y a pas d’arguments ; le caractère du client actuel est lu.
    # S'il n'y a pas d'activation, la chaîne 0 est imprimée.

    # Il n’y a pas d’arguments ; le caractère du client actuel est lu.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; le caractère du client actuel est lu.
- S'il n'y a pas d'activation, la chaîne 0 est imprimée.

### Activez une capacité principale uniquement lorsqu'il n'y en a pas d'active

```vb
# Activez une capacité principale uniquement lorsqu'il n'y en a pas d'active
#
# Lit le nom de la capacité de combat activée de votre personnage.
#
# String est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si
# aucune capacité n'est activée ou si un personnage est manquant. Il ne s'agit pas de capacités
# Integer, 0, ni de capacités ID, ni d'une confirmation d'un coup réussi.

SUB Main()
    # La comparaison est faite avec la chaîne 0. UsePrimaryAbility est appelé séparément.
    # Il s'agit d'une demande d'activation et non d'une preuve d'une frappe réussie. La
    # disponibilité dépend des armes et des règles du serveur.

    # La comparaison est faite avec la chaîne 0. UsePrimaryAbility est appelé séparément.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La comparaison est faite avec la chaîne 0. UsePrimaryAbility est appelé séparément.
- Il s'agit d'une demande d'activation et non d'une preuve d'une frappe réussie. La disponibilité dépend des armes et des règles du serveur.

### Convertir le nom en capacité ID

```vb
# Convertir le nom en capacité ID
#
# Lit le nom de la capacité de combat activée de votre personnage.
#
# String est le nom anglais de la capacité activée, par exemple Armor Ignore. Chaîne "0" si
# aucune capacité n'est activée ou si un personnage est manquant. Il ne s'agit pas de capacités
# Integer, 0, ni de capacités ID, ni d'une confirmation d'un coup réussi.

SUB Main()
    # GetAbilityID reçoit le nom renvoyé par getter.
    # La capacité ID n’est pas une arme ou un personnage serial. Premièrement, l’absence de capacité
    # active est exclue.

    # GetAbilityID reçoit le nom renvoyé par getter.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- GetAbilityID reçoit le nom renvoyé par getter.
- La capacité ID n’est pas une arme ou un personnage serial. Premièrement, l’absence de capacité active est exclue.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
