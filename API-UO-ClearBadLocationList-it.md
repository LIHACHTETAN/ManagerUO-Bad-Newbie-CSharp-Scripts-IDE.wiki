# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elimina tutte le coppie salvate da SetBadLocation.

## Sintassi esatta

```text
UO.ClearBadLocationList() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- Non cambia la mappa, i personaggi o gli ostacoli sul server. Viene cancellato solo l'elenco delle applicazioni runtime.
- L'array del percorso già ricevuto e l'istantanea dei divieti del percorso di corsa non vengono modificati. Per un nuovo risultato, ripetere la richiesta di percorso o ricominciare il movimento. L'elenco SetBadObject viene cancellato separatamente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Elimina tutte le coppie salvate da SetBadLocation. Lo stato di `BadLocations` viene letto o modificato. Non cambia la mappa, i personaggi o gli ostacoli sul server. Viene cancellato solo l'elenco delle applicazioni runtime. L'array del percorso già ricevuto e l'istantanea dei divieti del percorso di corsa non vengono modificati. Per un nuovo risultato, ripetere la richiesta di percorso o ricominciare il movimento. L'elenco SetBadObject viene cancellato separatamente.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: Unit - nessun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Cancella elenco

```vb
# Cancella elenco
#
# Elimina tutte le coppie salvate da SetBadLocation.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è
# true/false e non il numero di passi.

SUB Main()
    # Non ci sono parametri.
    # Non esiste alcun valore di ritorno.

    # Non ci sono parametri.
    UO.ClearBadLocationList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri.
- Non esiste alcun valore di ritorno.

### Inizia una nuova serie di divieti

```vb
# Inizia una nuova serie di divieti
#
# Elimina tutte le coppie salvate da SetBadLocation.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è
# true/false e non il numero di passi.

SUB Main()
    # Innanzitutto vengono eliminate le coppie precedenti, quindi ne viene aggiunta una nuova.
    # Non si tratta di un ostacolo fisico o di una modifica della carta cliente.

    # Innanzitutto vengono eliminate le coppie precedenti, quindi ne viene aggiunta una nuova.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Innanzitutto vengono eliminate le coppie precedenti, quindi ne viene aggiunta una nuova.
- Non si tratta di un ostacolo fisico o di una modifica della carta cliente.

### Ripetere il calcolo dopo la pulizia

```vb
# Ripetere il calcolo dopo la pulizia
#
# Elimina tutte le coppie salvate da SetBadLocation.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è
# true/false e non il numero di passi.

SUB Main()
    # L'obiettivo sono quattro celle a est, Optimized=TRUE, Accuracy=0.
    # Un array vuoto dopo la cancellazione potrebbe essere dovuto a un'ostruzione comune o a un
    # limite di ricerca.

    # L'obiettivo sono quattro celle a est, Optimized=TRUE, Accuracy=0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'obiettivo sono quattro celle a est, Optimized=TRUE, Accuracy=0.
- Un array vuoto dopo la cancellazione potrebbe essere dovuto a un'ostruzione comune o a un limite di ricerca.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
