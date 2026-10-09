# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risponde immediatamente a un server di destinazione già attivo serial.

## Sintassi esatta

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## Parametri

- `ObjID` — Serial/ID di un elemento o carattere, un numero o hex/stringa decimale, self/backpack/lasttarget/lastobject o il nome salvato AddObject. Questo non è type. Prima di agire su un oggetto con nome, controllare Exists; un alias non risolto dà serial 0.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- Senza un cursore del server attivo, non fa nulla e non crea una risposta differita. Per la preparazione preliminare, utilizzare WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- ClientRequest* locale e altri mirini callback non vengono elaborati da questo comando.
- Il server determina se la destinazione è valida. Per serial non in memoria, ID viene inviato con campi grafici/coordinate pari a zero.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Risponde immediatamente a un server di destinazione già attivo serial.

Moduli registrati:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

Senza un cursore del server attivo, non fa nulla e non crea una risposta differita. Per la preparazione preliminare, utilizzare WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Frammento testato C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

ClientRequest* locale e altri mirini callback non vengono elaborati da questo comando.

Frammento testato C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TargetToObject`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Rispondi per aprire la vista

```vb
# Rispondi per aprire la vista
#
# Risponde immediatamente a un server di destinazione già attivo serial.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # I parametri definiscono il carattere stesso.
    # Non viene aggiunto nulla alla coda dell'ambito futuro.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I parametri definiscono il carattere stesso.
- Non viene aggiunto nulla alla coda dell'ambito futuro.

### Prima aspetta la vista

```vb
# Prima aspetta la vista
#
# Risponde immediatamente a un server di destinazione già attivo serial.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # 3000: attesa massima in millisecondi; l'azione richiesta dalla vista deve essere eseguita
    # prima.
    # Il comando viene chiamato solo dopo la comparsa della vista; l'azione di gioco può quindi terminare
    # guasto del server.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 3000: attesa massima in millisecondi; L'azione che ha richiesto la vista deve essere eseguita in precedenza.
- Il comando viene chiamato solo dopo la comparsa della vista; l'azione di gioco potrebbe quindi terminare con un guasto del server.

### Controlla se c'è una risposta differita

```vb
# Controlla se c'è una risposta differita
#
# Risponde immediatamente a un server di destinazione già attivo serial.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # CancelTarget chiude il vecchio ambito e cancella la coda.
    # In assenza di un nuovo ambito, la sfida non crea anticipazione. L'output della coda rimane 0 se diverso
    # La sceneggiatura non l'ha cambiato.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CancelTarget chiude il vecchio ambito e cancella la coda.
- In assenza di un nuovo ambito, la sfida non crea anticipazione. L'output della coda rimane 0 a meno che un altro script non lo abbia modificato.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
