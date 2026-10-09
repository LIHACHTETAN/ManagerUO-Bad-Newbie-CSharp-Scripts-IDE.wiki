# UO.UseSecondaryAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Invoque une capacité d'arme supplémentaire.

## Syntaxe exacte

```text
UO.UseSecondaryAbility() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

## Comportement

- UseSecondaryAbility transmet GameActions.UseSecondaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.
- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
- GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteClientApiCompatibility

Invoque une capacité d'arme supplémentaire.

UseSecondaryAbility transmet GameActions.UseSecondaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. UseSecondaryAbility

UseSecondaryAbility transmet GameActions.UseSecondaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `UseSecondaryAbility`.

#### 3. UseSecondaryAbility

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

GameActions bascule le bit de sélection 0x80. Si l’aptitude est déjà sélectionnée, il envoie l’ID 0 et la désélectionne ; sinon il efface les deux bits, envoie l’ID choisi et le sélectionne localement. Répéter l’appel peut donc désactiver l’aptitude. Ce changement local ne confirme ni attaque réussie ni traitement du serveur.

Origine du projet: `src/ClassicUO.Client/Game/GameActions.cs`; fonction `UseSecondaryAbility`.

Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Invoque une capacité d'arme supplémentaire.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Invoque une capacité d'arme supplémentaire.

    # Invoque une capacité d'arme supplémentaire.
    UO.UseSecondaryAbility()
End Sub
```

**Explication des paramètres et du déroulement:**

- Invoque une capacité d'arme supplémentaire.

### Option explicite

```vb
# Option explicite
#
# Invoque une capacité d'arme supplémentaire.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # UseSecondaryAbility transmet GameActions.UseSecondaryAbility(_world) via Invoke.
    # Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

    # UseSecondaryAbility transmet GameActions.UseSecondaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.
    UO.Print(UO.GetWeaponAbilities())
    UO.UseSecondaryAbility()
End Sub
```

**Explication des paramètres et du déroulement:**

- UseSecondaryAbility transmet GameActions.UseSecondaryAbility(_world) via Invoke. Aucun signe d'acceptation n'est renvoyé ; la capacité active est vérifiée séparément.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Invoque une capacité d'arme supplémentaire.
#
# Unit - aucune valeur. Appelez sur une ligne séparée ; l'achèvement ne confirme pas l'action du serveur.

Sub Main()
    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que la demande a été complétée
    # serveur.

    # Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.
    UO.UseSecondaryAbility()
    UO.Print(UO.GetActiveAbility())
End Sub
```

**Explication des paramètres et du déroulement:**

- Dans les exemples, WAIT spécifie uniquement une pause de script ; la fin de la pause ne prouve pas que le serveur a complété la requête.

---

[ru](API-UO-UseSecondaryAbility) · [en](API-UO-UseSecondaryAbility-en) · [uk](API-UO-UseSecondaryAbility-uk) · [de](API-UO-UseSecondaryAbility-de) · [fr](API-UO-UseSecondaryAbility-fr) · [it](API-UO-UseSecondaryAbility-it) · [es](API-UO-UseSecondaryAbility-es) · [zh-tw](API-UO-UseSecondaryAbility-zh-tw) · [ja](API-UO-UseSecondaryAbility-ja) · [ko](API-UO-UseSecondaryAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
