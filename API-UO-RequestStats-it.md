# UO.RequestStats

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede il carattere status tramite serial.

## Sintassi esatta

```text
UO.RequestStats(ObjID:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr dopo viene letto il modello locale.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede il carattere status tramite serial.

RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr dopo viene letto il modello locale.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RequestStats

RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr dopo viene letto il modello locale.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequestStats`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede il carattere status tramite serial.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede il carattere status tramite serial.

    # Richiede il carattere status tramite serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede il carattere status tramite serial.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede il carattere status tramite serial.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array
    # caratteristiche e non si aspetta una risposta; GetHP/GetStr dopo viene letto il modello locale.

    # RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr dopo viene letto il modello locale.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestStats(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr dopo viene letto il modello locale.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede il carattere status tramite serial.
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
        UO.RequestStats(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-RequestStats) · [en](API-UO-RequestStats-en) · [uk](API-UO-RequestStats-uk) · [de](API-UO-RequestStats-de) · [fr](API-UO-RequestStats-fr) · [it](API-UO-RequestStats-it) · [es](API-UO-RequestStats-es) · [zh-tw](API-UO-RequestStats-zh-tw) · [ja](API-UO-RequestStats-ja) · [ko](API-UO-RequestStats-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
