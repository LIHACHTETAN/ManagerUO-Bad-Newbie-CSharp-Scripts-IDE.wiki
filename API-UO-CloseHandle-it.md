# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.

## Sintassi esatta

```text
UO.CloseHandle() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- CloseUO viene inviato allo stesso bridge.CloseHandle. Exit viene eseguito nel thread del gioco; se manca Client.Game, non c'è azione. Il comando non chiude uno gump separato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. CloseHandle

Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit. In questa fase vengono chiamati `CloseHandle`. CloseUO viene inviato allo stesso bridge.CloseHandle. Exit viene eseguito nel thread del gioco; se manca Client.Game, non c'è azione. Il comando non chiude uno gump separato.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CloseHandle`.

#### 2. CloseHandle

Il metodo `CloseHandle` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CloseHandle`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Terminare il cliente

```vb
# Terminare il cliente
#
# Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La chiamata richiede la chiusura dell'applicazione client.

    # La chiamata richiede la chiusura dell'applicazione client.
    UO.CloseHandle()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata richiede la chiusura dell'applicazione client.

### Condizione di terminazione esplicita

```vb
# Condizione di terminazione esplicita
#
# Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # L'esempio mostra una condizione controllata; il valore 0 mantiene il client aperto.

    # L'esempio mostra una condizione controllata; il valore 0 mantiene il client aperto.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'esempio mostra una condizione controllata; il valore 0 mantiene il client aperto.

### Procedura di completamento

```vb
# Procedura di completamento
#
# Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.
#
# Unit - Non esiste alcun valore restituito.

SUB FinishClient(enabled)
    # L'output viene inviato solo quando enabled è diverso da zero.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # Uno helper completamente dichiarato consente di abilitare esplicitamente l'output.

    FinishClient(0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Uno helper completamente dichiarato consente di abilitare esplicitamente l'output.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
