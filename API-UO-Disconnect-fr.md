# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.

## Syntaxe exacte

```text
UO.Disconnect() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Si le reconnect automatique est désactivé, BeginScriptControlledDisconnect enregistre le worker appelant pour le UO.Connect suivant. La session gestionnaire reçoit RequestDisconnect.
- Le client autonome appelle Socket.Disconnect et PrepareForReconnect. Lorsque global est activé, reconnect planifie explicitement la transition de scène enregistrée. Le LoginScene efface popup et renvoie Main.
- Le renvoi de Unit ne signale pas le résultat de la reconnexion. L'état de la connexion est lu séparément ; Les paramètres automatiques reconnect peuvent lancer une nouvelle entrée.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion. A ce stade, les `DisconnectClient` sont appelés. Si le reconnect automatique est désactivé, BeginScriptControlledDisconnect enregistre le worker appelant pour un UO.Connect ultérieur. La session gestionnaire reçoit RequestDisconnect. Le client autonome appelle Socket.Disconnect et PrepareForReconnect. Lorsque global est activé, reconnect planifie explicitement la transition de scène enregistrée. Le LoginScene efface popup et renvoie Main. Retour Unit ne rapporte pas le résultat de la reconnexion. L'état de la connexion est lu séparément ; Les paramètres automatiques du reconnect peuvent lancer une nouvelle entrée.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

La méthode `DisconnectClient` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `BeginScriptControlledDisconnect`, `PrepareForReconnect` sont appelés.

```csharp
public void DisconnectClient() => Invoke(() =>
        {
            // With AR enabled, let the automatic disconnect pause resume on
            // login. With AR disabled, this worker must reach its own Connect.
            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))
                _manager.BeginScriptControlledDisconnect(_scriptKey);
            if (_world.SessionControl is { } session)
            {
                session.RequestDisconnect();
                _manager.PrepareForReconnect();
                return;
            }
            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            // Disconnect also cancels any active or in-flight transport.
            NetClient.Socket.Disconnect();
            _manager.PrepareForReconnect();

            // Socket.Disconnect detaches its callback, so it does not trigger
            // GameScene's normal connection-loss handler. Schedule the same
            // preserving transition explicitly when automatic reconnect is on.
            // With AR off, keep the worker alive for a later UO.Connect call.
            if (Settings.GlobalSettings.Reconnect)
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();
            if (loginScene != null)
            {
                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;
                loginScene.PopupMessage = null;
                loginScene.CurrentLoginStep = LoginSteps.Main;
            }
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `DisconnectClient`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Désactiver la session

```vb
# Désactiver la session
#
# Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La commande annule à la fois le transport actif et installé.

    # La commande annule à la fois le transport actif et installé.
    UO.Disconnect()
END SUB
```

**Explication des paramètres et du déroulement:**

- La commande annule à la fois le transport actif et installé.

### Reconnexion explicite

```vb
# Reconnexion explicite
#
# Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Lorsque AR est éteint, l'appelant de worker peut joindre lui-même Connect.

    # Lorsque AR est éteint, l'appelant de worker peut joindre lui-même Connect.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Explication des paramètres et du déroulement:**

- Lorsque AR est éteint, l'appelant de worker peut joindre lui-même Connect.

### Déconnecter uniquement la session connectée

```vb
# Déconnecter uniquement la session connectée
#
# Déconnecte le transport client actuel ou installé et prépare les scripts pour la reconnexion.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La condition utilise un indicateur local pour la session en cours.

    # La condition utilise un indicateur local pour la session en cours.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La condition utilise un indicateur local pour la session en cours.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
