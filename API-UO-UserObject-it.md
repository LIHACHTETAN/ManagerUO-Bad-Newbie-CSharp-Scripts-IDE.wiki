# UO.UserObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

## Sintassi esatta

```text
UO.UserObject(serialOrName:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato e non aggiunge il nome AddObject.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. UserObject

Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato e non aggiunge il nome AddObject.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UserObject`.

#### 2. UseObject

Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato e non aggiunge il nome AddObject.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non
# nome graphic/type.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non
    # nome graphic/type.

    # Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non
# nome graphic/type.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato e
    # non aggiunge il nome AddObject.

    # Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato e non aggiunge il nome AddObject.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato e non aggiunge il nome AddObject.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Risolve da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non
# nome graphic/type.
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
        UO.UserObject(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-UserObject) · [en](API-UO-UserObject-en) · [uk](API-UO-UserObject-uk) · [de](API-UO-UserObject-de) · [fr](API-UO-UserObject-fr) · [it](API-UO-UserObject-it) · [es](API-UO-UserObject-es) · [zh-tw](API-UO-UserObject-zh-tw) · [ja](API-UO-UserObject-ja) · [ko](API-UO-UserObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
