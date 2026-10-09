# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client globale.

## Sintassi esatta

```text
UO.GetARStatus() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1: reconnect automatico è abilitato; 0 - disabilitato.

## Comportamento

- SessionControl.AutoReconnect ha la priorità. Se manca SessionControl, viene utilizzato Settings.GlobalSettings.Reconnect. Si tratta di un'impostazione, non dello stato della connessione corrente o del numero di tentativi.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client globale. In questa fase vengono chiamati `GetAutoReconnect`. SessionControl.AutoReconnect ha la priorità. Se SessionControl non è disponibile, viene utilizzato Settings.GlobalSettings.Reconnect. Si tratta di un'impostazione, non dello stato della connessione corrente o del numero di tentativi.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

Il metodo `GetAutoReconnect` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetAutoReconnect`.

Risultato del comando esterno: Integer 1 - reconnect automatico è abilitato; 0 - disabilitato.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client
# globale.
#
# Integer 1: reconnect automatico è abilitato; 0 - disabilitato.

SUB Main()
    # La lettura non si connette.

    # La lettura non si connette.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La lettura non si connette.

### Corrispondenza con connessione

```vb
# Corrispondenza con connessione
#
# Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client
# globale.
#
# Integer 1: reconnect automatico è abilitato; 0 - disabilitato.

SUB Main()
    # L'impostazione AR e la connessione effettiva sono due valori separati.

    # L'impostazione AR e la connessione effettiva sono due valori separati.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'impostazione AR e la connessione effettiva sono due valori separati.

### Connessione manuale quando AR è spento

```vb
# Connessione manuale quando AR è spento
#
# Legge il flag per la riconnessione automatica della sessione del gestore corrente o del client
# globale.
#
# Integer 1: reconnect automatico è abilitato; 0 - disabilitato.

SUB Main()
    # Connect manuale è consentito quando reconnect automatico è disabilitato.

    # Connect manuale è consentito quando reconnect automatico è disabilitato.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Connect manuale è consentito quando reconnect automatico è disabilitato.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
