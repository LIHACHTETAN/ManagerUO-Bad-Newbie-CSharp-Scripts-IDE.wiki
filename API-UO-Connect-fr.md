# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande la connexion ou la reconnexion de la session client en cours.

## Syntaxe exacte

```text
UO.Connect() -> Unit
```

## Paramètres

Aucun paramètre.

## Retour

Unit - Il n'y a pas de valeur de retour.

## Comportement

- Dans une session gestionnaire, appelle SessionControl.RequestConnect. Dans le client autonome, la connexion active/préparée reste inchangée.
- Pour GameScene, il prévoit une reconnexion sauvegardée afin de ne pas changer de scene lors de son Update. Dans LoginScene, utilise le compte actuel et le mot de passe enregistré, active Reconnect et appelle Connect avec shard/character mémorisé même lorsque le reconnect automatique est désactivé.
- L'équipe n'attend pas d'entrer dans le monde. Vérifiez UO.Connected après une attente séparée si d'autres actions nécessitent une connexion.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Demande la connexion ou la reconnexion de la session client en cours. A ce stade, les `ConnectClient` sont appelés. Dans une session gestionnaire, appelle SessionControl.RequestConnect. Dans le client autonome, la connexion active/préparée reste inchangée. Pour GameScene, il prévoit une reconnexion sauvegardée afin de ne pas changer de scene lors de son Update. Dans LoginScene, il utilise le compte actuel et le mot de passe enregistré, active Reconnect et appelle Connect avec shard/character enregistré même lorsque le reconnect automatique est désactivé. L'équipe n'attend pas d'entrer dans le monde. Vérifiez le UO.Connected après une attente séparée si d'autres actions nécessitent une connexion.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

La méthode `ConnectClient` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void ConnectClient() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
            {
                session.RequestConnect();
                return;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)
                return;

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            if (loginScene == null)
            {
                GameScene gameScene = Client.Game.GetScene<GameScene>();
                if (gameScene != null)
                {
                    // This API normally runs from YokoScripts.Update inside
                    // GameScene.Update. Replacing the scene reentrantly would
                    // clear the world underneath the remainder of that frame.
                    gameScene.RequestReconnectPreservingYoko();
                    return;
                }

                loginScene = new LoginScene(_world);
                Client.Game.SetScene(loginScene);
            }

            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string password = LoginScene.ResolveReconnectPassword(account);

            // UO.Connect means reconnect the current character, including the
            // remembered shard/character selection, even when global automatic
            // reconnect is disabled.
            loginScene.Reconnect = true;
            loginScene.Connect(
                account,
                password
            );
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `ConnectClient`.

Résultat de la commande externe : Unit - aucune valeur de retour.


## Exemples

### Se connecter

```vb
# Se connecter
#
# Demande la connexion ou la reconnexion de la session client en cours.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # L'appel initie uniquement une connexion.

    # L'appel initie uniquement une connexion.
    UO.Connect()
END SUB
```

**Explication des paramètres et du déroulement:**

- L'appel initie uniquement une connexion.

### Connectez-vous quand il n'y a pas de connexion

```vb
# Connectez-vous quand il n'y a pas de connexion
#
# Demande la connexion ou la reconnexion de la session client en cours.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # La vérification peut éviter une nouvelle demande.

    # La vérification peut éviter une nouvelle demande.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La vérification peut éviter une nouvelle demande.

### Vérifier l'état plus tard

```vb
# Vérifier l'état plus tard
#
# Demande la connexion ou la reconnexion de la session client en cours.
#
# Unit - Il n'y a pas de valeur de retour.

SUB Main()
    # Attendre 1000 ms ne garantit pas l’entrée ; la sortie affiche le drapeau actuel réel.

    # Attendre 1000 ms ne garantit pas l’entrée ; la sortie affiche le drapeau actuel réel.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Explication des paramètres et du déroulement:**

- Attendre 1000 ms ne garantit pas l’entrée ; la sortie affiche le drapeau actuel réel.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
