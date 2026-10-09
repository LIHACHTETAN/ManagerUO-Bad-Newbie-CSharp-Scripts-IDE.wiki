# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.

## Syntaxe exacte

```text
UO.EquipLastWeapon() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Bridge stocke _lastRightHand et _lastLeftHand. Un serial droit non nul est transmis à Equip (OneHanded), un gauche non nul est transmis à Equip (TwoHanded). Les entrées vides sont ignorées. Ce sont deux requêtes possibles, et non une récupération atomique confirmée par le serveur.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Demande le rééquipement des derniers éléments enregistrés de droite et de gauche. A ce stade, les `EquipLastWeapon` sont appelés. Bridge stocke _lastRightHand et _lastLeftHand. Un serial droit non nul est transmis à Equip (OneHanded), un gauche non nul est transmis à Equip (TwoHanded). Les entrées vides sont ignorées. Ce sont deux requêtes possibles, et non une récupération atomique confirmée par le serveur.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

La méthode `EquipLastWeapon` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `EquipLastWeapon`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Restaurer l'arme

```vb
# Restaurer l'arme
#
# Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Seules les mains bridge serial enregistrées sont utilisées.

    # Seules les mains bridge serial enregistrées sont utilisées.
    UO.EquipLastWeapon()
END SUB
```

**Explication des paramètres et du déroulement:**

- Seules les mains bridge serial enregistrées sont utilisées.

### S'il y a une connexion

```vb
# S'il y a une connexion
#
# Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Les tests de connexion sont effectués avant l'envoi des demandes.

    # Les tests de connexion sont effectués avant l'envoi des demandes.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les tests de connexion sont effectués avant l'envoi des demandes.

### Procédure de récupération

```vb
# Procédure de récupération
#
# Demande le rééquipement des derniers éléments enregistrés de droite et de gauche.
#
# Unit - Il n'y a pas de valeur de retour.

SUB RestoreWeapons()
    # Ne renvoie pas la confirmation d'équipement.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # Un helper entièrement déclaré entraîne la restauration d'une paire de mains.

    RestoreWeapons()
END SUB
```

**Explication des paramètres et du déroulement:**

- Un helper entièrement déclaré entraîne la restauration d'une paire de mains.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
