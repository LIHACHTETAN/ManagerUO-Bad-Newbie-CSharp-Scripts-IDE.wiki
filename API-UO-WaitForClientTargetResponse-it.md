# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.

## Sintassi esatta

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## Parametri

- `MaxWaitTimeMS` — Tempo massimo in millisecondi. 0 e valori negativi danno un controllo, senza attendere indefinitamente.

## Restituisce

Integer 1 - è già stata ricevuta una risposta, compreso l'annullamento; 0 - il timeout è scaduto. Per 1, controlla comunque la lunghezza di ClientTargetResponse. Con 0, il cursore stesso non si chiude automaticamente.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- L'attesa avviene nel thread dello script ad intervalli fino a 25 ms e viene interrotta interrompendo lo script.
- Senza il precedente ClientRequest*, una nuova selezione non inizia.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.

Moduli registrati:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

L'attesa avviene nel thread dello script ad intervalli fino a 25 ms e viene interrotta interrompendo lo script.

Frammento testato C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Senza il precedente ClientRequest*, una nuova selezione non inizia.

Frammento testato C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitForClientTargetResponse`.

Integer 1 - è già stata ricevuta una risposta, compreso l'annullamento; 0 - il timeout è scaduto. Per 1, controlla comunque la lunghezza di ClientTargetResponse. Con 0, il cursore stesso non si chiude automaticamente.


## Esempi

### Seleziona un oggetto o un personaggio

```vb
# Seleziona un oggetto o un personaggio
#
# Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 - è già stata ricevuta una risposta, compreso l'annullamento; 0 - il timeout è scaduto. Con 1 è tutto uguale
# controllare la lunghezza ClientTargetResponse. Con 0, il cursore stesso non si chiude automaticamente.

SUB Main()
    # 5000: fare clic sul timeout di attesa in millisecondi. La nuova query reimposta il risultato precedente.
    # Una serie di cinque campi indica l'oggetto selezionato. result[0] - serial, non type.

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
# Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 - è già stata ricevuta una risposta, compreso l'annullamento; 0 - il timeout è scaduto. Con 1 è tutto uguale
# controllare la lunghezza ClientTargetResponse. Con 0, il cursore stesso non si chiude automaticamente.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. La tessera del mondo serial result[0] è uguale a 0.
    # Tipo, coordinate e serial sono campi separati. Non è presente alcun indice di livello statico in questo array.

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
# Attende il completamento della selezione locale ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1 - è già stata ricevuta una risposta, compreso l'annullamento; 0 - il timeout è scaduto. Con 1 è tutto uguale
# controllare la lunghezza ClientTargetResponse. Con 0, il cursore stesso non si chiude automaticamente.

SUB Main()
    # CancelTarget annulla la selezione locale; callback restituisce un risultato vuoto.
    # ClientTargetResponsePresent restituisce 1, ma la lunghezza dell'array è 0. Non accedere a result[0] senza
    # controlli di lunghezza.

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
