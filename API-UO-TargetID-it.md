# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'ID del cursore di destinazione corrente.

## Sintassi esatta

```text
UO.TargetID() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer è il bit 32 dello ID del cursore, non lo serial dell'ultimo oggetto. Se non è presente alcun cursore, viene restituito 0. Se è impostato il bit più significativo, Integer è negativo; Int2Hex salva i suoi pezzi. cursorID=0 reale e l'ambito locale possono anche dare 0: controllare l'attività di TargetPresent. In questo client non viene utilizzata la speciale sostituzione diversa da zero per lo zero ID.

## Comportamento

- LastTarget/GetSerial("lasttarget") si riferisce all'oggetto selezionato, TargetID si riferisce alla richiesta di destinazione. Questi valori non possono essere sostituiti tra loro.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge l'ID del cursore di destinazione corrente.

Moduli registrati:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") si riferisce all'oggetto selezionato, TargetID si riferisce alla richiesta di destinazione. Questi valori non possono essere sostituiti tra loro.

Frammento testato C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

LastTarget/GetSerial("lasttarget") si riferisce all'oggetto selezionato, TargetID si riferisce alla richiesta di destinazione. Questi valori non possono essere sostituiti tra loro.

Frammento testato C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTargetCursorId`.

Integer è il bit 32 dello ID del cursore, non lo serial dell'ultimo oggetto. Se non è presente alcun cursore, viene restituito 0. Se è impostato il bit più significativo, Integer è negativo; Int2Hex salva i suoi pezzi. cursorID=0 reale e l'ambito locale possono anche dare 0: controllare l'attività di TargetPresent. In questo client non viene utilizzata la speciale sostituzione diversa da zero per lo zero ID.


## Esempi

### Stampa ID del cursore attivo

```vb
# Stampa ID del cursore attivo
#
# Legge l'ID del cursore di destinazione corrente.
#
# Integer è il bit 32 dello ID del cursore, non lo serial dell'ultimo oggetto. Quando non è presente alcun cursore
# 0 ritorna. Se è impostato il bit più significativo, Integer è negativo; Int2Hex salva i suoi pezzi.
# Il vero cursorID=0 e la vista locale possono anche dare 0: controlla TargetPresent per
# determinazione dell'attività. In questo client, la speciale sostituzione diversa da zero per zero ID non lo è
# usato.

SUB Main()
    # Non ci sono argomenti.
    # Int2Hex consente di vedere tutti i bit di ID, compreso il bit più significativo.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- Int2Hex consente di vedere tutti i bit di ID, compreso il bit più significativo.

### Distinguere tra due tipi di ID

```vb
# Distinguere tra due tipi di ID
#
# Legge l'ID del cursore di destinazione corrente.
#
# Integer è il bit 32 dello ID del cursore, non lo serial dell'ultimo oggetto. Quando non è presente alcun cursore
# 0 ritorna. Se è impostato il bit più significativo, Integer è negativo; Int2Hex salva i suoi pezzi.
# Il vero cursorID=0 e la vista locale possono anche dare 0: controlla TargetPresent per
# determinazione dell'attività. In questo client, la speciale sostituzione diversa da zero per zero ID non lo è
# usato.

SUB Main()
    # cursor - Mirino ID, object - Oggetto serial.
    # In TargetToObject viene trasmesso object e non cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- cursor - Mirino ID, object - Oggetto serial.
- In TargetToObject viene trasmesso object e non cursor.

### Controllare dopo aver aspettato

```vb
# Controllare dopo aver aspettato
#
# Legge l'ID del cursore di destinazione corrente.
#
# Integer è il bit 32 dello ID del cursore, non lo serial dell'ultimo oggetto. Quando non è presente alcun cursore
# 0 ritorna. Se è impostato il bit più significativo, Integer è negativo; Int2Hex salva i suoi pezzi.
# Il vero cursorID=0 e la vista locale possono anche dare 0: controlla TargetPresent per
# determinazione dell'attività. In questo client, la speciale sostituzione diversa da zero per zero ID non lo è
# usato.

SUB Main()
    # 1000: timeout di attesa in millisecondi.
    # Il segno dell'avvenimento è il risultato WaitForTarget; il segno di cursor non viene controllato per questo.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1000: timeout di attesa in millisecondi.
- Il segno dell'avvenimento è il risultato WaitForTarget; il segno di cursor non viene controllato per questo.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
