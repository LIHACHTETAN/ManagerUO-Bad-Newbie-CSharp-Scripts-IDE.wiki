# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Apre un mirino locale per selezionare manualmente un oggetto o un personaggio.

## Sintassi esatta

```text
UO.ClientRequestObjectTarget() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- Il risultato precedente di questo runtime viene ripristinato. Il comando ritorna immediatamente, senza attendere un clic.
- Il risultato viene letto tramite ClientTargetResponse dopo WaitForClientTargetResponse o ClientTargetResponsePresent.
- L'interruzione di una procedura in esecuzione rimuove l'ambito ad essa appartenente nel frame più vicino. Se un'altra richiesta ha già sostituito il cursore, l'annullamento non viene influenzato.
- Non è possibile utilizzare contemporaneamente un mirino dell'interfaccia client per due selezioni manuali indipendenti. Non avviare una nuova richiesta finché quella precedente non è stata elaborata.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Apre un mirino locale per selezionare manualmente un oggetto o un personaggio. In questa fase vengono chiamati `RequestClientTarget`. Il risultato precedente di questo runtime viene ripristinato. Il comando ritorna immediatamente, senza attendere un clic. Il risultato viene letto tramite ClientTargetResponse dopo WaitForClientTargetResponse o ClientTargetResponsePresent. L'interruzione di una procedura in esecuzione rimuove l'ambito ad essa appartenente nel frame più vicino. Se un'altra richiesta ha già sostituito il cursore, l'annullamento non viene influenzato. Non è possibile utilizzare contemporaneamente un mirino dell'interfaccia client per due selezioni manuali indipendenti. Non avviare una nuova richiesta finché quella precedente non è stata elaborata.

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

Il metodo `RequestClientTarget` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `ReleaseObjectSelection`.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequestClientTarget`.

Risultato del comando esterno: Unit - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Seleziona un oggetto o un personaggio

```vb
# Seleziona un oggetto o un personaggio
#
# Apre un mirino locale per selezionare manualmente un oggetto o un personaggio.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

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
# Apre un mirino locale per selezionare manualmente un oggetto o un personaggio.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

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
# Apre un mirino locale per selezionare manualmente un oggetto o un personaggio.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come
# true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato
# effettivo Unit.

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

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
