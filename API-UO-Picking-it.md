# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se il cursore del client è occupato da un oggetto prelevato.

## Sintassi esatta

```text
UO.Picking() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 — ItemHold.Enabled installato; 0 - non installato. Questo è uno stato del client, non ID o una conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- La lettura non solleva né lascia cadere un oggetto.
- Per il tuo trasferimento controlla anche il risultato Drag/DragItem; il cursore occupato di qualcun altro non significa che l'oggetto desiderato è stato preso con successo.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Picking

Controlla se il cursore del client è occupato da un oggetto prelevato.

Moduli registrati:
```text
UO.Picking() -> Integer
```

La lettura non solleva né lascia cadere un oggetto.

Frammento testato C#:
```csharp
public int Picking() => bridge.Picking();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Picking`.

#### 2. Picking

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per il tuo trasferimento controlla anche il risultato Drag/DragItem; il cursore occupato di qualcun altro non significa che l'oggetto desiderato è stato preso con successo.

Frammento testato C#:
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Picking`.

Integer 1 — ItemHold.Enabled installato; 0 - non installato. Questo è uno stato del client, non ID o una conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.


## Esempi

### Mostra lo stato

```vb
# Mostra lo stato
#
# Controlla se il cursore del client è occupato da un oggetto prelevato.
#
# Integer 1 — ItemHold.Enabled installato; 0 - non installato. Questo è lo stato del client, non ID e non
# conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.

SUB Main()
    # Non ci sono argomenti.
    # Uscite 1 o 0.

    UO.Print(STR(UO.Picking()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- Uscite 1 o 0.

### Controllare le mani occupate prima di afferrare

```vb
# Controllare le mani occupate prima di afferrare
#
# Controlla se il cursore del client è occupato da un oggetto prelevato.
#
# Integer 1 — ItemHold.Enabled installato; 0 - non installato. Questo è lo stato del client, non ID e non
# conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.

SUB Main()
    # Un argomento Drag indica l'intero stack e timeout=0.
    # Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti contemporaneamente.

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un argomento Drag indica l'intero stack e timeout=0.
- Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti contemporaneamente.

### Attendi il cursore libero con limite

```vb
# Attendi il cursore libero con limite
#
# Controlla se il cursore del client è occupato da un oggetto prelevato.
#
# Integer 1 — ItemHold.Enabled installato; 0 - non installato. Questo è lo stato del client, non ID e non
# conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.

SUB Main()
    # Il controllo viene ripetuto fino a venti volte con pause di 50 ms.
    # Il comando non rilascia il cursore né annulla la mossa di qualcun altro.

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo viene ripetuto fino a venti volte con pause di 50 ms.
- Il comando non rilascia il cursore né annulla la mossa di qualcun altro.

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
