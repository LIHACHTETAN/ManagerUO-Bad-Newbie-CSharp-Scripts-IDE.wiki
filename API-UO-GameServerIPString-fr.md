# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l'adresse du serveur configurée à partir des paramètres globaux du client.

## Syntaxe exacte

```text
UO.GameServerIPString() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

String - Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.

## Comportement

- GameServerAddress dans le bridge actuel lit le paramètre global IP. Il ne s'agit pas d'une requête DNS/réseau, ni d'une vérification de l'adresse du peer réel ; une session gestionnaire peut avoir ses propres paramètres de connexion.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit l'adresse du serveur configurée à partir des paramètres globaux du client. GameServerAddress dans le bridge actuel lit le paramètre global IP. Il ne s'agit pas d'une requête DNS/réseau, ni d'une vérification de l'adresse du peer réel ; une session gestionnaire peut avoir ses propres paramètres de connexion.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

Résultat de la commande externe : String - Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.


## Exemples

### Lire l'adresse

```vb
# Lire l'adresse
#
# Lit l'adresse du serveur configurée à partir des paramètres globaux du client.
#
# String - Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.

SUB Main()
    # Renvoie le paramètre global actuel IP.

    # Renvoie le paramètre global actuel IP.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Explication des paramètres et du déroulement:**

- Renvoie le paramètre global actuel IP.

### Vérifier l'adresse vide

```vb
# Vérifier l'adresse vide
#
# Lit l'adresse du serveur configurée à partir des paramètres globaux du client.
#
# String - Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.

SUB Main()
    # Une valeur vide indique aucune configuration et non une défaillance réseau mesurée.

    # Une valeur vide indique aucune configuration et non une défaillance réseau mesurée.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Une valeur vide indique aucune configuration et non une défaillance réseau mesurée.

### Enregistrer la photo

```vb
# Enregistrer la photo
#
# Lit l'adresse du serveur configurée à partir des paramètres globaux du client.
#
# String - Settings.GlobalSettings.IP ou une chaîne vide s'il n'y a pas de valeur.

SUB Main()
    # La variable stocke la chaîne obtenue par le premier appel.

    # La variable stocke la chaîne obtenue par le premier appel.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Explication des paramètres et du déroulement:**

- La variable stocke la chaîne obtenue par le premier appel.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
