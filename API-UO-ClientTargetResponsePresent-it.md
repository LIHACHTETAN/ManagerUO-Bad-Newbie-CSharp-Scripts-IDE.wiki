# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale.

## Sintassi esatta

```text
UO.ClientTargetResponsePresent() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 - callback ha già risposto, compreso l'annullamento; 0 - la nuova selezione non è ancora stata completata. Il valore 1 non garantisce l'esistenza dell'oggetto: quando cancellato, ClientTargetResponse restituisce uno Array vuoto.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Non significa la presenza di un server visibile e non descrive la coda WaitTarget.
- La lettura del risultato non cancella questo flag; viene ripristinato al successivo ClientRequest*.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale. In questa fase vengono chiamati `ClientTargetResponsePresent`. Non significa la presenza di un server visibile e non descrive la coda WaitTarget. La lettura del risultato non cancella questo flag; viene ripristinato dal successivo ClientRequest*.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

Il metodo `ClientTargetResponsePresent` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClientTargetResponsePresent`.

Risultato del comando esterno: Integer 1 - callback ha già risposto, compreso l'annullamento; 0 - la nuova selezione non è ancora stata completata. Il valore 1 non garantisce l'esistenza dell'oggetto: quando cancellato, ClientTargetResponse restituisce uno Array vuoto.


## Esempi

### Seleziona un oggetto o un personaggio

```vb
# Seleziona un oggetto o un personaggio
#
# Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale.
#
# Integer 1 - callback ha già risposto, compreso l'annullamento; 0 - la nuova selezione non è
# ancora stata completata. Il valore 1 non garantisce l'esistenza dell'oggetto: quando
# cancellato, ClientTargetResponse restituisce uno Array vuoto.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # 5000: fare clic sul timeout di attesa in millisecondi. La nuova query reimposta il risultato
    # precedente.
    # Una serie di cinque campi indica l'oggetto selezionato. result[0] - serial, non type.

    # 5000: fare clic sul timeout di attesa in millisecondi. La nuova query reimposta il risultato precedente.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 5000: fare clic sul timeout di attesa in millisecondi. La nuova query reimposta il risultato precedente.
- Una serie di cinque campi indica l'oggetto selezionato. result[0] - serial, non type.

### Leggi le coordinate della tessera selezionata

```vb
# Leggi le coordinate della tessera selezionata
#
# Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale.
#
# Integer 1 - callback ha già risposto, compreso l'annullamento; 0 - la nuova selezione non è
# ancora stata completata. Il valore 1 non garantisce l'esistenza dell'oggetto: quando
# cancellato, ClientTargetResponse restituisce uno Array vuoto.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tessera del mondo serial result[0] è uguale
    # a 0.
    # Tipo, coordinate e serial sono campi separati. Non è presente alcun indice di livello statico
    # in questo array.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tessera del mondo serial result[0] è uguale a 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tessera del mondo serial result[0] è uguale a 0.
- Tipo, coordinate e serial sono campi separati. Non è presente alcun indice di livello statico in questo array.

### Cancel è una risposta, ma non un oggetto

```vb
# Cancel è una risposta, ma non un oggetto
#
# Controlla se è stata ricevuta una risposta all'ultima richiesta di selezione locale.
#
# Integer 1 - callback ha già risposto, compreso l'annullamento; 0 - la nuova selezione non è
# ancora stata completata. Il valore 1 non garantisce l'esistenza dell'oggetto: quando
# cancellato, ClientTargetResponse restituisce uno Array vuoto.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # CancelTarget annulla la selezione locale; callback restituisce un risultato vuoto.
    # ClientTargetResponsePresent restituisce 1, ma la lunghezza dell'array è 0. Non accedere a
    # result[0] senza verificare la lunghezza.

    # CancelTarget annulla la selezione locale; callback restituisce un risultato vuoto.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CancelTarget annulla la selezione locale; callback restituisce un risultato vuoto.
- ClientTargetResponsePresent restituisce 1, ma la lunghezza dell'array è 0. Non accedere a result[0] senza verificare la lunghezza.

---

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
