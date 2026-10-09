# UO.UpdateObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un aggiornamento a un oggetto già caricato.

## Sintassi esatta

```text
UO.UpdateObject(id:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Per Mobile si chiama RequestMobileStatus(..., true), per Item - SingleClick. Se serial non è presente in entrambe le tabelle locali, non viene eseguita alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. UpdateObject

Richiede un aggiornamento a un oggetto già caricato.

Per Mobile si chiama RequestMobileStatus(..., true), per Item - SingleClick. Se serial non è presente in entrambe le tabelle locali, non viene eseguita alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UpdateObject`.

#### 2. UpdateObject

Per Mobile si chiama RequestMobileStatus(..., true), per Item - SingleClick. Se serial non è presente in entrambe le tabelle locali, non viene eseguita alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UpdateObject`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede un aggiornamento a un oggetto già caricato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede un aggiornamento a un oggetto già caricato.

    # Richiede un aggiornamento a un oggetto già caricato.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede un aggiornamento a un oggetto già caricato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede un aggiornamento a un oggetto già caricato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Per Mobile si chiama RequestMobileStatus(..., true), per Item - SingleClick. Se serial
    # non è presente in entrambe le tabelle locali, non viene eseguita alcuna azione. Questo non sta caricando un oggetto sconosciuto e
    # nessuna conferma di aggiornamento.

    # Per Mobile si chiama RequestMobileStatus(..., true), per Item - SingleClick. Se serial non è presente in entrambe le tabelle locali, non viene eseguita alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UpdateObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Per Mobile si chiama RequestMobileStatus(..., true), per Item - SingleClick. Se serial non è presente in entrambe le tabelle locali, non viene eseguita alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede un aggiornamento a un oggetto già caricato.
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
        UO.UpdateObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-UpdateObject) · [en](API-UO-UpdateObject-en) · [uk](API-UO-UpdateObject-uk) · [de](API-UO-UpdateObject-de) · [fr](API-UO-UpdateObject-fr) · [it](API-UO-UpdateObject-it) · [es](API-UO-UpdateObject-es) · [zh-tw](API-UO-UpdateObject-zh-tw) · [ja](API-UO-UpdateObject-ja) · [ko](API-UO-UpdateObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
