# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove il server locale gump il cui ServerSerial corrisponde allo ID passato.

## Sintassi esatta

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Parametri

- `ID` — Integer/numerico ID gump rispetto a ServerSerial. Questo non è un indice di elenco, né è local serial.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Scorre ServerGumpsUnsafe, scatta un'istantanea di tutte le corrispondenze e chiama Dispose. Non invia il pulsante 0 o il risultato del modulo al server. Se non ci sono corrispondenze, non cambia nulla.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove il server locale gump il cui ServerSerial corrisponde allo ID passato. In questa fase vengono chiamati `CloseClientGump`. Scorre ServerGumpsUnsafe, scatta un'istantanea di tutte le corrispondenze e chiama Dispose. Non invia il pulsante 0 o il risultato del modulo al server. Se non ci sono corrispondenze, non cambia nulla.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

Il metodo `CloseClientGump` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CloseClientGump`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Chiudere il primo gump con ID

```vb
# Chiudere il primo gump con ID
#
# Rimuove il server locale gump il cui ServerSerial corrisponde allo ID passato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # GetGumpID fornisce server ID; CloseClientGump elimina le finestre locali corrispondenti.

    # GetGumpID fornisce server ID; CloseClientGump elimina le finestre locali corrispondenti.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetGumpID fornisce server ID; CloseClientGump elimina le finestre locali corrispondenti.

### ID da variabile

```vb
# ID da variabile
#
# Rimuove il server locale gump il cui ServerSerial corrisponde allo ID passato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Specificare ID del server desiderato gump; nessuna corrispondenza è accettabile.

    # Specificare ID del server desiderato gump; nessuna corrispondenza è accettabile.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Specificare ID del server desiderato gump; nessuna corrispondenza è accettabile.

### Richiusura

```vb
# Richiusura
#
# Rimuove il server locale gump il cui ServerSerial corrisponde allo ID passato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Dopo la prima Dispose, la seconda chiusura solitamente non trova più la finestra.

    # Dopo la prima Dispose, la seconda chiusura solitamente non trova più la finestra.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo la prima Dispose, la seconda chiusura solitamente non trova più la finestra.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
