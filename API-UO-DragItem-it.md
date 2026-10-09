# UO.DragItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prende un oggetto specifico e lo ricorda per DropItem questo runtime.

## Sintassi esatta

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```

## Parametri

- `ObjID` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.
- `Count` — Il numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove.

## Restituisce

Integer 1 — il cliente ha accettato l'aumento; 0: elemento non trovato o PickUp non riuscito. I metadati di compatibilità Any non indicano un tipo di risultato arbitrario. Questo non è serial.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Entrambi gli argomenti sono obbligatori. Non è prevista alcuna attesa incorporata per la conferma; la forma Drag(id,amount,timeout) aggiunge l'aspettativa di uno Picking locale.
- Dopo una cattura riuscita, completa l'azione DropItem. Un elemento selezionato manualmente con il mouse non imposta la memoria DragItem del dato runtime.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Raccoglie un oggetto specifico e lo ricorda per DropItem questo runtime. In questa fase vengono chiamati `DragItem`. Entrambi gli argomenti sono obbligatori. Non è prevista alcuna attesa incorporata per la conferma; la forma Drag(id,amount,timeout) aggiunge l'aspettativa di uno Picking locale. Dopo una cattura riuscita, completa l'azione DropItem. Un elemento selezionato manualmente con il mouse non imposta la memoria DragItem dello runtime specificato.

```csharp
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. DragItem

Il metodo `DragItem` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `DragItem`.

Risultato del comando esterno: Integer 1 - il cliente ha accettato l'aumento; 0: elemento non trovato o PickUp non riuscito. I metadati di compatibilità Any non indicano un tipo di risultato arbitrario. Questo non è serial.


## Esempi

### Rilancia l'intero stack

```vb
# Rilancia l'intero stack
#
# Prende un oggetto specifico e lo ricorda per DropItem questo runtime.
#
# Integer 1 — il cliente ha accettato l'aumento; 0: elemento non trovato o PickUp non riuscito.
# I metadati di compatibilità Any non indicano un tipo di risultato arbitrario. Questo non è
# serial.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # Da ObjID=loot a AddObject, Count=0 - l'intero stack.
    # La seconda squadra lascia cadere lo stesso oggetto raccolto.

    # Da ObjID=loot a AddObject, Count=0 - l'intero stack.
    IF UO.DragItem('loot', 0) THEN
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Da ObjID=loot a AddObject, Count=0 - l'intero stack.
- La seconda squadra lascia cadere lo stesso oggetto raccolto.

### Aumenta cinque unità

```vb
# Aumenta cinque unità
#
# Prende un oggetto specifico e lo ricorda per DropItem questo runtime.
#
# Integer 1 — il cliente ha accettato l'aumento; 0: elemento non trovato o PickUp non riuscito.
# I metadati di compatibilità Any non indicano un tipo di risultato arbitrario. Questo non è
# serial.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # Sostituisci ObjID con il tuo serial. Count=5 si riferisce alle unità dello stesso stack.
    # La posizione di 44/55 è all'interno dello zaino.

    # Sostituisci ObjID con il tuo serial. Count=5 si riferisce alle unità dello stesso stack.
    IF UO.DragItem(0x40001234, 5) THEN
        VAR ok = UO.DropItem('backpack', 44, 55, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituisci ObjID con il tuo serial. Count=5 si riferisce alle unità dello stesso stack.
- La posizione di 44/55 è all'interno dello zaino.

### Mostra acquisizione non riuscita

```vb
# Mostra acquisizione non riuscita
#
# Prende un oggetto specifico e lo ricorda per DropItem questo runtime.
#
# Integer 1 — il cliente ha accettato l'aumento; 0: elemento non trovato o PickUp non riuscito.
# I metadati di compatibilità Any non indicano un tipo di risultato arbitrario. Questo non è
# serial.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # picked — Integer 1/0.
    # Non chiamare DropItem dopo una cattura fallita: il cursore potrebbe appartenere ad un'altra
    # attività.

    # picked — Integer 1/0.
    VAR picked = UO.DragItem('loot', 0)
    IF picked = 0 THEN
        UO.Print('Item was not picked up')
    ELSE
        VAR ok = UO.DropItem('backpack', -1, -1, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- picked — Integer 1/0.
- Non chiamare DropItem dopo una cattura fallita: il cursore potrebbe appartenere ad un'altra attività.

---

[ru](API-UO-DragItem) · [en](API-UO-DragItem-en) · [uk](API-UO-DragItem-uk) · [de](API-UO-DragItem-de) · [fr](API-UO-DragItem-fr) · [it](API-UO-DragItem-it) · [es](API-UO-DragItem-es) · [zh-tw](API-UO-DragItem-zh-tw) · [ja](API-UO-DragItem-ja) · [ko](API-UO-DragItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
