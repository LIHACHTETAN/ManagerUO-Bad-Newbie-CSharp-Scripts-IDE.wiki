# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione.

## Sintassi esatta

```text
UO.Disconnect() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Se lo reconnect automatico è disattivato, BeginScriptControlledDisconnect salva lo worker chiamante per il successivo UO.Connect. La sessione del manager riceve RequestDisconnect.
- Il client autonomo chiama Socket.Disconnect e PrepareForReconnect. Quando globale è abilitato, reconnect pianifica esplicitamente la transizione della scena salvata. LoginScene cancella popup e restituisce Main.
- La restituzione di Unit non riporta il risultato della riconnessione. Lo stato della connessione viene letto separatamente; le impostazioni automatiche di reconnect possono avviare una nuova voce.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione. In questa fase vengono chiamati `DisconnectClient`. Se lo reconnect automatico è disattivato, BeginScriptControlledDisconnect salva lo worker chiamante per UO.Connect successivo. La sessione del manager riceve RequestDisconnect. Il client autonomo chiama Socket.Disconnect e PrepareForReconnect. Quando globale è abilitato, reconnect pianifica esplicitamente la transizione della scena salvata. LoginScene cancella popup e restituisce Main. Return Unit non riporta il risultato della riconnessione. Lo stato della connessione viene letto separatamente; Le impostazioni automatiche di reconnect possono avviare una nuova voce.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

Il metodo `DisconnectClient` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `BeginScriptControlledDisconnect`, `PrepareForReconnect`.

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

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DisconnectClient`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Disabilita sessione

```vb
# Disabilita sessione
#
# Disconnette il trasporto client corrente o installato e prepara gli script per la
# riconnessione.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il comando annulla sia il trasporto attivo che quello installato.

    # Il comando annulla sia il trasporto attivo che quello installato.
    UO.Disconnect()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il comando annulla sia il trasporto attivo che quello installato.

### Riconnessione esplicita

```vb
# Riconnessione esplicita
#
# Disconnette il trasporto client corrente o installato e prepara gli script per la
# riconnessione.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Quando AR è spento, il chiamante di worker può raggiungere lui stesso Connect.

    # Quando AR è spento, il chiamante di worker può raggiungere lui stesso Connect.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Quando AR è spento, il chiamante di worker può raggiungere lui stesso Connect.

### Disconnettere solo la sessione connessa

```vb
# Disconnettere solo la sessione connessa
#
# Disconnette il trasporto client corrente o installato e prepara gli script per la
# riconnessione.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La condizione utilizza un flag locale per la sessione corrente.

    # La condizione utilizza un flag locale per la sessione corrente.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La condizione utilizza un flag locale per la sessione corrente.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
