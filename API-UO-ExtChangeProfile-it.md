# UO.ExtChangeProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.

## Sintassi esatta

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```

## Parametri

- `ProfileName` — Il nome del profilo/personaggio salvato risolto da TryResolveProfileCharacter per lo shard selezionato. Un nome vuoto/sconosciuto dà -4.
- `ShardName` — Nome opzionale shard. Un valore vuoto utilizza CurrentProfile.ServerName, World.ServerName o LastServerName.
- `CharName` — Nome del personaggio facoltativo. Un valore vuoto utilizza il nome del profilo salvato.

## Restituisce

Integer: 0 - la scelta è preparata; -2: la sessione del manager o la connessione/il mondo di gioco sono attivi; -3 - viene eseguito più di uno script; -4 - nome profilo/shard non consentito.

## Comportamento

- ChangeProfile trasmette shard/character vuoto; ExtChangeProfile consente shard e character espliciti. Nella sessione del manager, devi selezionare un'altra sessione in ClassicUO Manager: la sessione in esecuzione salva il suo profilo.
- In caso di successo, salva e scarica il profilo corrente, modifica LastServerName, salva le impostazioni e assegna il successivo character. La connessione stessa non si avvia; Connect viene richiamato separatamente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa. In questa fase vengono chiamati `ChangeProfileSelection`. ChangeProfile trasmette shard/character vuoti; ExtChangeProfile consente shard e character espliciti. Nella sessione del manager, devi selezionare un'altra sessione in ClassicUO Manager: la sessione in esecuzione salva il suo profilo. In caso di successo, salva e scarica il profilo corrente, modifica LastServerName, salva le impostazioni e assegna il successivo character. La connessione stessa non si avvia; Connect viene richiesto separatamente.

```csharp
case "extchangeprofile":
                {
                    string requestedProfile = Text(0);
                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;
                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;
                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ChangeProfileSelection

Il metodo `ChangeProfileSelection` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int ChangeProfileSelection(string profileName, string shardName, string characterName) => Invoke(() =>
        {
            if (_world.SessionControl != null)
            {
                ReportStatus("Choose another profile in ClassicUO Manager. A running session keeps its own profile.");
                return -2;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting || _world.InGame)
                return -2;
            if (_manager.RunningScriptCount > 1)
                return -3;
            if (string.IsNullOrWhiteSpace(profileName))
                return -4;

            string targetShard = !string.IsNullOrWhiteSpace(shardName)
                ? shardName.Trim()
                : !string.IsNullOrWhiteSpace(ProfileManager.CurrentProfile?.ServerName)
                    ? ProfileManager.CurrentProfile.ServerName
                    : !string.IsNullOrWhiteSpace(_world.ServerName) && _world.ServerName != "_"
                        ? _world.ServerName
                        : Settings.GlobalSettings.LastServerName;
            if (string.IsNullOrWhiteSpace(targetShard))
                return -4;

            if (!ProfileManager.TryResolveProfileCharacter(targetShard, profileName.Trim(), out string storedCharacter))
                return -4;

            string targetCharacter = !string.IsNullOrWhiteSpace(characterName)
                ? characterName.Trim()
                : storedCharacter;

            ProfileManager.SaveCurrentProfile();
            ProfileManager.UnLoadProfile();
            Settings.GlobalSettings.LastServerName = targetShard;
            Settings.GlobalSettings.Save();
            if (!string.IsNullOrWhiteSpace(targetCharacter))
                LastCharacterManager.OverrideLastCharacter(targetCharacter, false);
            return 0;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ChangeProfileSelection`.

Risultato del comando esterno: Integer: 0 - la scelta è preparata; -2: la sessione del manager o la connessione/il mondo di gioco sono attivi; -3 - viene eseguito più di uno script; -4 - nome profilo/shard non consentito.


## Esempi

### Controllare il codice errore

```vb
# Controllare il codice errore
#
# Modifica il profilo selezionato per la successiva connessione self-client quando la sessione
# viene disconnessa.
#
# Integer: 0 - la scelta è preparata; -2: la sessione del manager o la connessione/il mondo di
# gioco sono attivi; -3 - viene eseguito più di uno script; -4 - nome profilo/shard non
# consentito.

SUB Main()
    # Utilizza il nome del profilo effettivamente salvato; un codice negativo descrive un guasto.

    # Utilizza il nome del profilo effettivamente salvato; un codice negativo descrive un guasto.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    UO.Print(STR(status))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Utilizza il nome del profilo effettivamente salvato; un codice negativo descrive un guasto.

### Nome vuoto

```vb
# Nome vuoto
#
# Modifica il profilo selezionato per la successiva connessione self-client quando la sessione
# viene disconnessa.
#
# Integer: 0 - la scelta è preparata; -2: la sessione del manager o la connessione/il mondo di
# gioco sono attivi; -3 - viene eseguito più di uno script; -4 - nome profilo/shard non
# consentito.

SUB Main()
    # Un client standalone disabilitato senza altre violazioni restituisce -4 per un nome vuoto.

    # Un client standalone disabilitato senza altre violazioni restituisce -4 per un nome vuoto.
    VAR status = UO.ExtChangeProfile('')
    UO.Print(STR(status))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un client standalone disabilitato senza altre violazioni restituisce -4 per un nome vuoto.

### Connessione dopo la selezione riuscita

```vb
# Connessione dopo la selezione riuscita
#
# Modifica il profilo selezionato per la successiva connessione self-client quando la sessione
# viene disconnessa.
#
# Integer: 0 - la scelta è preparata; -2: la sessione del manager o la connessione/il mondo di
# gioco sono attivi; -3 - viene eseguito più di uno script; -4 - nome profilo/shard non
# consentito.

SUB Main()
    # Connect viene chiamato solo dopo il codice 0; La risposta del server non è stata ancora
    # confermata.

    # Connect viene chiamato solo dopo il codice 0; La risposta del server non è stata ancora confermata.
    VAR status = UO.ExtChangeProfile('ExampleProfile')
    IF status = 0 THEN
        UO.Connect()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Connect viene chiamato solo dopo il codice 0; La risposta del server non è stata ancora confermata.

---

[ru](API-UO-ExtChangeProfile) · [en](API-UO-ExtChangeProfile-en) · [uk](API-UO-ExtChangeProfile-uk) · [de](API-UO-ExtChangeProfile-de) · [fr](API-UO-ExtChangeProfile-fr) · [it](API-UO-ExtChangeProfile-it) · [es](API-UO-ExtChangeProfile-es) · [zh-tw](API-UO-ExtChangeProfile-zh-tw) · [ja](API-UO-ExtChangeProfile-ja) · [ko](API-UO-ExtChangeProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
