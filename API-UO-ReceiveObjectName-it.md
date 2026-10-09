# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede il nome dell'oggetto single-click con una query.

## Sintassi esatta

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `timeout` — Integer opzionale, millisecondi; predefinito 0. Un valore negativo non aggiunge anticipazione.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.ReceiveObjectName chiama Click(id), quindi attende finché max(0,timeout) finché GetName(id) è vuoto; fa una pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.
- Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa potrebbe indicare timeout.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ReceiveObjectName

Richiede il nome dell'oggetto single-click con una query.

Bridge.ReceiveObjectName chiama Click(id), quindi attende finché max(0,timeout) finché GetName(id) è vuoto; fa una pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName chiama Click(id), quindi attende finché max(0,timeout) finché GetName(id) è vuoto; fa una pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ReceiveObjectName`.

Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa potrebbe indicare timeout.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede il nome dell'oggetto single-click con una query.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede il nome dell'oggetto single-click con una query.

    # Richiede il nome dell'oggetto single-click con una query.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede il nome dell'oggetto single-click con una query.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede il nome dell'oggetto single-click con una query.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.ReceiveObjectName chiama Click(id), quindi attende fino a max(0,timeout) fino a GetName(id)
    # vuoto; fa una pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.

    # Bridge.ReceiveObjectName chiama Click(id), quindi attende finché max(0,timeout) finché GetName(id) è vuoto; fa una pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.ReceiveObjectName chiama Click(id), quindi attende finché max(0,timeout) finché GetName(id) è vuoto; fa una pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede il nome dell'oggetto single-click con una query.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente;
    # la fine dell'attesa potrebbe indicare timeout.

    # Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa potrebbe indicare timeout.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa potrebbe indicare timeout.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
