# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la connessione o la riconnessione della sessione client corrente.

## Sintassi esatta

```text
UO.Connect() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- In una sessione del manager, chiama SessionControl.RequestConnect. Nel client autonomo, la connessione attiva/preparata viene lasciata invariata.
- Per GameScene, pianifica una riconnessione salvata per non cambiare scene durante il suo Update. In LoginScene, utilizza l'account corrente e la password salvata, attiva Reconnect e chiama Connect con shard/character ricordato anche quando lo reconnect automatico è disattivato.
- La squadra non aspetta di entrare nel mondo. Controllare UO.Connected dopo un'attesa separata se ulteriori azioni richiedono una connessione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Richiede la connessione o la riconnessione della sessione client corrente. In questa fase vengono chiamati `ConnectClient`. In una sessione manager, chiama SessionControl.RequestConnect. Nel client autonomo, la connessione attiva/preparata viene lasciata invariata. Per GameScene, pianifica una riconnessione salvata per non cambiare scene durante il suo Update. In LoginScene, utilizza l'account corrente e la password salvata, attiva Reconnect e chiama Connect con shard/character salvato anche quando lo reconnect automatico è disattivato. La squadra non aspetta di entrare nel mondo. Controllare lo UO.Connected dopo un'attesa separata se ulteriori azioni richiedono una connessione.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

Il metodo `ConnectClient` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ConnectClient`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Connettiti

```vb
# Connettiti
#
# Richiede la connessione o la riconnessione della sessione client corrente.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La chiamata avvia solo una connessione.

    # La chiamata avvia solo una connessione.
    UO.Connect()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata avvia solo una connessione.

### Connetti quando non c'è connessione

```vb
# Connetti quando non c'è connessione
#
# Richiede la connessione o la riconnessione della sessione client corrente.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La verifica può evitare una nuova richiesta.

    # La verifica può evitare una nuova richiesta.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La verifica può evitare una nuova richiesta.

### Controlla lo stato più tardi

```vb
# Controlla lo stato più tardi
#
# Richiede la connessione o la riconnessione della sessione client corrente.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # L'attesa di 1000 ms non garantisce l'ingresso; l'output mostra il flag corrente effettivo.

    # L'attesa di 1000 ms non garantisce l'ingresso; l'output mostra il flag corrente effettivo.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'attesa di 1000 ms non garantisce l'ingresso; l'output mostra il flag corrente effettivo.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
