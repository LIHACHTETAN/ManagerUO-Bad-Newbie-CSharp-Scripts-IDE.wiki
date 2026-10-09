# UO.UseObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; L'articolo non è stato cercato per type.

## Sintassi esatta

```text
UO.UseObject(ObjID:Any) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(id:String) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- GetObject risolve l'alias; il nome sconosciuto dà -1. Dopo aver chiamato runtime, aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. UseObject

Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; L'articolo non è stato cercato per type.

GetObject risolve l'alias; il nome sconosciuto dà -1. Dopo aver chiamato runtime, aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UseObject`.

#### 2. UseObject

GetObject risolve l'alias; il nome sconosciuto dà -1. Dopo aver chiamato runtime, aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; soggetto
# non cercato type.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; soggetto
    # non cercato type.

    # Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; L'articolo non è stato cercato per type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; L'articolo non è stato cercato per type.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; soggetto
# non cercato type.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # GetObject risolve l'alias; il nome sconosciuto dà -1. Dopo aver chiamato runtime aggiorna TicksUse
    # valore UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.

    # GetObject risolve l'alias; il nome sconosciuto dà -1. Dopo aver chiamato runtime, aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetObject risolve l'alias; il nome sconosciuto dà -1. Dopo aver chiamato runtime, aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede l'utilizzo dell'oggetto da parte di serial. Bridge chiama GameActions.DoubleClick; soggetto
# non cercato type.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists controlla solo il caricamento di oggetti locali
    If UO.Exists(id) Then
        UO.UseObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-UseObject) · [en](API-UO-UseObject-en) · [uk](API-UO-UseObject-uk) · [de](API-UO-UseObject-de) · [fr](API-UO-UseObject-fr) · [it](API-UO-UseObject-it) · [es](API-UO-UseObject-es) · [zh-tw](API-UO-UseObject-zh-tw) · [ja](API-UO-UseObject-ja) · [ko](API-UO-UseObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
