# UO.MoveOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Disabilita i passaggi chiave PMove compatibili.

## Sintassi esatta

```text
UO.MoveOff() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- Modifica il flag MoveEnabled nello stato runtime. Questo non è un blocco caratteri universale: NewMoveXY, MoveXYZ, Step e il mouse non sono controllati da questo flag.
- MoveOff non arresta uno Pathfinder già in esecuzione; richiede MoverStop.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. MoveOff

Disabilita i passaggi chiave PMove compatibili.

Moduli registrati:
```text
UO.MoveOff() -> Unit
```

Modifica il flag MoveEnabled nello stato runtime. Questo non è un blocco caratteri universale: NewMoveXY, MoveXYZ, Step e il mouse non sono controllati da questo flag.

Frammento testato C#:
```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `MoveOff`.

#### 2. EnableMove

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

MoveOff non arresta uno Pathfinder già in esecuzione; richiede MoverStop.

Frammento testato C#:
```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `EnableMove`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Modificare la risoluzione dei passaggi chiave

```vb
# Modificare la risoluzione dei passaggi chiave
#
# Disabilita i passaggi chiave PMove compatibili.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Non ci sono argomenti.
    # Il flag PMove viene modificato, senza valore restituito.

    UO.MoveOff()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- Il flag PMove viene modificato, senza valore restituito.

### Consenti esplicitamente il seguente PMove

```vb
# Consenti esplicitamente il seguente PMove
#
# Disabilita i passaggi chiave PMove compatibili.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # MoveOn include i passaggi chiave prima di PMove; MoveOff si spegne dopo il normale completamento.
    # Questi sono comandi sequenziali; un flag disabilitato non significa un arresto di emergenza per tutte le procedure.

    UO.MoveOn()
    UO.PMove(UO.GetX() + 1, UO.GetY())
    UO.MoveOff()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MoveOn include i passaggi chiave prima di PMove; MoveOff si spegne dopo il normale completamento.
- Questi sono comandi sequenziali; un flag disabilitato non significa un arresto di emergenza per tutte le procedure.

### Disattiva i passaggi e rimuovi il percorso automatico separatamente

```vb
# Disattiva i passaggi e rimuovi il percorso automatico separatamente
#
# Disabilita i passaggi chiave PMove compatibili.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Le due squadre controllano diversi meccanismi di movimento.
    # Move() legge il percorso automatico; non consideratelo un test di MoveEnabled.

    UO.MoveOff()
    UO.MoverStop()
    UO.Print(STR(UO.Move()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le due squadre controllano diversi meccanismi di movimento.
- Move() legge il percorso automatico; non consideratelo un test di MoveEnabled.

---

[ru](API-UO-MoveOff) · [en](API-UO-MoveOff-en) · [uk](API-UO-MoveOff-uk) · [de](API-UO-MoveOff-de) · [fr](API-UO-MoveOff-fr) · [it](API-UO-MoveOff-it) · [es](API-UO-MoveOff-es) · [zh-tw](API-UO-MoveOff-zh-tw) · [ja](API-UO-MoveOff-ja) · [ko](API-UO-MoveOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
