# UO.DropItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Reimposta un oggetto precedentemente preso con successo da Drag/DragItem nello stesso runtime.

## Sintassi esatta

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```

## Parametri

- `MoveIntoID` — destinazione Serial, backpack o impostare il nome AddObject. Il numero 0 significa terra. Utilizza backpack anziché self: questo argomento di basso livello risolve self in un carattere serial.
- `X` — Per un contenitore: un posto all'interno del gump (-1/65535 automaticamente); per la terra - mondo X.
- `Y` — Per un contenitore: un posto all'interno del gump (-1/65535 automaticamente); per la terra - mondo Y.
- `Z` — Altezza di caduta; nel contenitore solitamente 0, a terra il punto effettivo è Z.

## Restituisce

Integer 1 - il reset è stato inviato e il cursore è contrassegnato come Dropped; 0 - DragItem non riuscito, il cursore è cambiato/non è disponibile oppure l'assegnazione non è valida. I metadati di compatibilità Any non modificano questo risultato. Questa non è una quantità o serial.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Tutti e quattro gli argomenti sono obbligatori. Questa opzione non riprende l'oggetto; Drop e MoveItem eseguono un trasferimento completo su serial.
- Viene verificato che sia l'oggetto memorizzato da questo runtime ad essere trattenuto. Un oggetto preso da qualcun altro o preso con le mani non deve cadere accidentalmente.
- Dopo l'invio, la memoria di acquisizione viene cancellata. L'impostazione di GrabDelay aggiunge una pausa al flusso dello script. Il guasto del server è possibile dopo la restituzione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Reimposta un elemento precedentemente preso con successo da Drag/DragItem nello stesso runtime. In questa fase vengono chiamati `DropDraggedItem`. Tutti e quattro gli argomenti sono obbligatori. Questa opzione non riprende l'oggetto; Drop e MoveItem eseguono un trasferimento completo su serial. Viene verificato che sia l'oggetto memorizzato da questo runtime ad essere trattenuto. Un oggetto preso da qualcun altro o preso con le mani non deve cadere accidentalmente. Dopo l'invio, la memoria di acquisizione viene cancellata. GrabDelay installato aggiunge una pausa nel flusso dello script. Il guasto del server è possibile dopo la restituzione.

```csharp
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. DropDraggedItem

Il metodo `DropDraggedItem` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`. Lo stato di `GrabDelay` viene letto o modificato.

```csharp
public int DropDraggedItem(int targetContainerId, int x, int y, int z)
        {
            int item = _draggedItem;
            if (item == 0)
            {
                Error("UO.DropItem: DragItem must successfully pick up an item first.");
                return 0;
            }
            bool dropped = Invoke(() =>
            {
                var hold = Client.UO?.World?.ItemHold;
                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition
                    || targetContainerId == item
                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))
                    return false;
                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));
                return hold.Dropped;
            });
            if (dropped) _draggedItem = 0;
            if (dropped && State.GrabDelay > 0)
                Wait(State.GrabDelay);
            return dropped ? 1 : 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DropDraggedItem`.

Risultato del comando esterno: Integer 1 - viene inviato il reset e il cursore viene contrassegnato come Dropped; 0 - DragItem non riuscito, il cursore è cambiato/non è disponibile oppure l'assegnazione non è valida. I metadati di compatibilità Any non modificano questo risultato. Questa non è una quantità o serial.


## Esempi

### Posto automatico nello zaino

```vb
# Posto automatico nello zaino
#
# Reimposta un oggetto precedentemente preso con successo da Drag/DragItem nello stesso runtime.
#
# Integer 1 - il reset è stato inviato e il cursore è contrassegnato come Dropped; 0 - DragItem
# non riuscito, il cursore è cambiato/non è disponibile oppure l'assegnazione non è valida. I
# metadati di compatibilità Any non modificano questo risultato. Questa non è una quantità o
# serial.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # MoveIntoID=backpack, X/Y=-1, Z=0.
    # L'acquisizione riuscita viene verificata prima del rilascio.

    # MoveIntoID=backpack, X/Y=-1, Z=0.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- L'acquisizione riuscita viene verificata prima del rilascio.

### Spazio all'interno del petto

```vb
# Spazio all'interno del petto
#
# Reimposta un oggetto precedentemente preso con successo da Drag/DragItem nello stesso runtime.
#
# Integer 1 - il reset è stato inviato e il cursore è contrassegnato come Dropped; 0 - DragItem
# non riuscito, il cursore è cambiato/non è disponibile oppure l'assegnazione non è valida. I
# metadati di compatibilità Any non modificano questo risultato. Questa non è una quantità o
# serial.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # chest è specificato tramite AddObject. X=60/Y=70 - coordinate nel suo gump.
    # amount=10 si riferisce a Drag, DropItem non ha una propria quantità.

    # chest è specificato tramite AddObject. X=60/Y=70 - coordinate nel suo gump.
    IF UO.Drag('loot', 10) THEN
        VAR ok = UO.DropItem('chest', 60, 70, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- chest è specificato tramite AddObject. X=60/Y=70 - coordinate nel suo gump.
- amount=10 si riferisce a Drag, DropItem non ha una propria quantità.

### Posizionalo a terra sotto il personaggio

```vb
# Posizionalo a terra sotto il personaggio
#
# Reimposta un oggetto precedentemente preso con successo da Drag/DragItem nello stesso runtime.
#
# Integer 1 - il reset è stato inviato e il cursore è contrassegnato come Dropped; 0 - DragItem
# non riuscito, il cursore è cambiato/non è disponibile oppure l'assegnazione non è valida. I
# metadati di compatibilità Any non modificano questo risultato. Questa non è una quantità o
# serial.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # MoveIntoID=0 sceglie chiaramente la terra.
    # X/Y/Z è un punto globale, non le coordinate del container.

    # MoveIntoID=0 sceglie chiaramente la terra.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem(0, x, y, z)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MoveIntoID=0 sceglie chiaramente la terra.
- X/Y/Z è un punto globale, non le coordinate del container.

---

[ru](API-UO-DropItem) · [en](API-UO-DropItem-en) · [uk](API-UO-DropItem-uk) · [de](API-UO-DropItem-de) · [fr](API-UO-DropItem-fr) · [it](API-UO-DropItem-it) · [es](API-UO-DropItem-es) · [zh-tw](API-UO-DropItem-zh-tw) · [ja](API-UO-DropItem-ja) · [ko](API-UO-DropItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
