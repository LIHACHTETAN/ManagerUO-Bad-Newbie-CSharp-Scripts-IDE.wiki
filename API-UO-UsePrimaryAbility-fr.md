# UO.UsePrimaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Invoque la capacité principale de l'arme.

## Syntaxe exacte

```text
UO.UsePrimaryAbility() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
- GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Invoque la capacité principale de l'arme.

UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. UsePrimaryAbility

UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UsePrimaryAbility`.

#### 3. UsePrimaryAbility

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

Origine du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `UsePrimaryAbility`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Invoque la capacité principale de l'arme.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Invoque la capacité principale de l'arme.

    # Invoque la capacité principale de l'arme.
    UO.UsePrimaryAbility()
End Sub
```

**Explication des paramètres et du déroulement:**

- Invoque la capacité principale de l'arme.

### Option explicite

```vb
# Option explicite
#
# Invoque la capacité principale de l'arme.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Retournable
    # il n'y a aucun signe d'acceptation ; la capacité active est vérifiée séparément.

    # UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.
    UO.Print(UO.GetWeaponAbilities())
    UO.UsePrimaryAbility()
End Sub
```

**Explication des paramètres et du déroulement:**

- UsePrimaryAbility transmet GameActions.UsePrimaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Invoque la capacité principale de l'arme.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.UsePrimaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-UsePrimaryAbility) · [en](API-UO-UsePrimaryAbility-en) · [uk](API-UO-UsePrimaryAbility-uk) · [de](API-UO-UsePrimaryAbility-de) · [fr](API-UO-UsePrimaryAbility-fr) · [it](API-UO-UsePrimaryAbility-it) · [es](API-UO-UsePrimaryAbility-es) · [zh-tw](API-UO-UsePrimaryAbility-zh-tw) · [ja](API-UO-UsePrimaryAbility-ja) · [ko](API-UO-UsePrimaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
