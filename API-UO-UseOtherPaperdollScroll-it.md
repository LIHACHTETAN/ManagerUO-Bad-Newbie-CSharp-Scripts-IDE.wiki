# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.

## Sintassi esatta

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura paperdoll e non attende che venga aperta.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.

ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura paperdoll e non attende che venga aperta.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura paperdoll e non attende che venga aperta.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.

    # Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura paperdoll e
    # non aspetta che si apra.

    # ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura paperdoll e non attende che venga aperta.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura paperdoll e non attende che venga aperta.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Utilizza i caratteri da serial a bridge.UseObject specificati, solitamente sbloccando un carattere paperdoll.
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
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
