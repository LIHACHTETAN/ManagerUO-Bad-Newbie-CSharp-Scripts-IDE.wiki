# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'impostazione di pausa dello script quando il gestore è disabilitato.

## Sintassi esatta

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 — PauseScriptsOnDisconnect abilitato; 0 - disabilitato.

## Comportamento

- Legge il flag del manager, non la pausa corrente di un singolo script. La chiamata in sé non viene messa in pausa né riattivata.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge l'impostazione di pausa dello script quando il gestore è disabilitato. In questa fase vengono chiamati `GetPauseScriptOnDisconnectStatus`. Legge il flag del manager, non la pausa corrente di un singolo script. La chiamata in sé non viene messa in pausa né riattivata.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

Il metodo `GetPauseScriptOnDisconnectStatus` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetPauseScriptOnDisconnectStatus`.

Risultato del comando esterno: Integer 1 - PauseScriptsOnDisconnect abilitato; 0 - disabilitato.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Legge l'impostazione di pausa dello script quando il gestore è disabilitato.
#
# Integer 1 — PauseScriptsOnDisconnect abilitato; 0 - disabilitato.

SUB Main()
    # Il valore descrive l'impostazione del gestore.

    # Il valore descrive l'impostazione del gestore.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore descrive l'impostazione del gestore.

### Controllare la connessione separatamente

```vb
# Controllare la connessione separatamente
#
# Legge l'impostazione di pausa dello script quando il gestore è disabilitato.
#
# Integer 1 — PauseScriptsOnDisconnect abilitato; 0 - disabilitato.

SUB Main()
    # Il flag di configurazione e la connessione vengono letti in modo indipendente.

    # Il flag di configurazione e la connessione vengono letti in modo indipendente.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il flag di configurazione e la connessione vengono letti in modo indipendente.

### Risparmia valore

```vb
# Risparmia valore
#
# Legge l'impostazione di pausa dello script quando il gestore è disabilitato.
#
# Integer 1 — PauseScriptsOnDisconnect abilitato; 0 - disabilitato.

SUB Main()
    # La variabile contiene un'istantanea dell'impostazione al momento della lettura.

    # La variabile contiene un'istantanea dell'impostazione al momento della lettura.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La variabile contiene un'istantanea dell'impostazione al momento della lettura.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
