# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du client global.

## Syntaxe exacte

```text
UO.GetARStatus() -> Any
```

## Paramètres

Aucun paramètre.

## Retour

Integer 1 — le reconnect automatique est activé ; 0 - désactivé.

## Comportement

- SessionControl.AutoReconnect est prioritaire. Si SessionControl est manquant, Settings.GlobalSettings.Reconnect est utilisé. Il s'agit d'un paramètre et non de l'état de la connexion actuelle ou du nombre de tentatives.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du client global. A ce stade, les `GetAutoReconnect` sont appelés. SessionControl.AutoReconnect est prioritaire. Si SessionControl n’est pas disponible, Settings.GlobalSettings.Reconnect est utilisé. Il s'agit d'un paramètre et non de l'état de la connexion actuelle ou du nombre de tentatives.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

La méthode `GetAutoReconnect` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetAutoReconnect`.

Résultat de la commande externe : Integer 1 - le reconnect automatique est activé ; 0 - désactivé.


## Exemples

### Lire le paramètre

```vb
# Lire le paramètre
#
# Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du
# client global.
#
# Integer 1 — le reconnect automatique est activé ; 0 - désactivé.

SUB Main()
    # La lecture ne se connecte pas.

    # La lecture ne se connecte pas.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Explication des paramètres et du déroulement:**

- La lecture ne se connecte pas.

### Correspondance avec connexion

```vb
# Correspondance avec connexion
#
# Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du
# client global.
#
# Integer 1 — le reconnect automatique est activé ; 0 - désactivé.

SUB Main()
    # Le paramètre AR et la connexion réelle sont deux valeurs distinctes.

    # Le paramètre AR et la connexion réelle sont deux valeurs distinctes.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Explication des paramètres et du déroulement:**

- Le paramètre AR et la connexion réelle sont deux valeurs distinctes.

### Connexion manuelle lorsque le AR est éteint

```vb
# Connexion manuelle lorsque le AR est éteint
#
# Lit l'indicateur de reconnexion automatique de la session de gestionnaire actuelle ou du
# client global.
#
# Integer 1 — le reconnect automatique est activé ; 0 - désactivé.

SUB Main()
    # Connect manuellement est autorisé lorsque le reconnect automatique est désactivé.

    # Connect manuellement est autorisé lorsque le reconnect automatique est désactivé.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Connect manuellement est autorisé lorsque le reconnect automatique est désactivé.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
