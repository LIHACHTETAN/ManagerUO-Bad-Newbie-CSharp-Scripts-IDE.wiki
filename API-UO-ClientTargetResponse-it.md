# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Copia il risultato dell'ultimo ClientRequest* locale in un array.

## Sintassi esatta

```text
UO.ClientTargetResponse() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array su cinque Integer: [0]=serial oggetto (0 vicino al suolo/statico), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Viene restituito un array vuoto prima della selezione, dopo essere stato reimpostato da una nuova richiesta o in caso di annullamento o selezione inappropriata. Mancano hue, map, indice del livello statico e attributo land/static. Questo non è un oggetto con campi denominati.

## Comportamento

- La lettura non consuma il risultato: può essere riletto. Il nuovo ClientRequest* lo sostituisce.
- Controlla sempre GetArrayLength(result)=5 prima di accedere agli indici.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Copia il risultato dell'ultimo ClientRequest* locale in un array. In questa fase vengono chiamati `ClientTargetResponse`. La lettura non consuma il risultato: può essere riletto. Il nuovo ClientRequest* lo sostituisce. Controlla sempre GetArrayLength(result)=5 prima di accedere agli indici.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

Il metodo `ClientTargetResponse` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClientTargetResponse`.

Risultato del comando esterno: Array su cinque Integer: [0]=serial oggetto (0 vicino al suolo/statico), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Viene restituito un array vuoto prima della selezione, dopo essere stato reimpostato da una nuova richiesta o in caso di annullamento o selezione inappropriata. Mancano hue, map, indice del livello statico e attributo land/static. Questo non è un oggetto con campi denominati.


## Esempi

### Seleziona un oggetto o un personaggio

```vb
# Seleziona un oggetto o un personaggio
#
# Copia il risultato dell'ultimo ClientRequest* locale in un array.
#
# Array su cinque Integer: [0]=serial oggetto (0 vicino al suolo/statico), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. Viene restituito un array vuoto prima della selezione, dopo essere stato
# reimpostato da una nuova richiesta o in caso di annullamento o selezione inappropriata.
# Mancano hue, map, indice del livello statico e attributo land/static. Questo non è un oggetto
# con campi denominati.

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
# Copia il risultato dell'ultimo ClientRequest* locale in un array.
#
# Array su cinque Integer: [0]=serial oggetto (0 vicino al suolo/statico), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. Viene restituito un array vuoto prima della selezione, dopo essere stato
# reimpostato da una nuova richiesta o in caso di annullamento o selezione inappropriata.
# Mancano hue, map, indice del livello statico e attributo land/static. Questo non è un oggetto
# con campi denominati.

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
# Copia il risultato dell'ultimo ClientRequest* locale in un array.
#
# Array su cinque Integer: [0]=serial oggetto (0 vicino al suolo/statico), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. Viene restituito un array vuoto prima della selezione, dopo essere stato
# reimpostato da una nuova richiesta o in caso di annullamento o selezione inappropriata.
# Mancano hue, map, indice del livello statico e attributo land/static. Questo non è un oggetto
# con campi denominati.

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
