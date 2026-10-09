# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la rimozione di un membro del gruppo da parte di serial.

## Sintassi esatta

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyRemove chiama RequestPartyRemoveMember. La risoluzione dipende dal ruolo del personaggio e del server corrente; l'elenco dei partecipanti non viene modificato in modo sincrono da questo comando.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede la rimozione di un membro del gruppo da parte di serial.

PartyRemove chiama RequestPartyRemoveMember. La risoluzione dipende dal ruolo del personaggio e del server corrente; l'elenco dei partecipanti non viene modificato in modo sincrono da questo comando.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove chiama RequestPartyRemoveMember. La risoluzione dipende dal ruolo del personaggio e del server corrente; l'elenco dei partecipanti non viene modificato in modo sincrono da questo comando.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyRemove`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede la rimozione di un membro del gruppo da parte di serial.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la rimozione di un membro del gruppo da parte di serial.

    # Richiede la rimozione di un membro del gruppo da parte di serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la rimozione di un membro del gruppo da parte di serial.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la rimozione di un membro del gruppo da parte di serial.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartyRemove chiama RequestPartyRemoveMember. La risoluzione dipende dal ruolo del personaggio corrente e
    # server; l'elenco dei partecipanti non viene modificato in modo sincrono da questo comando.

    # PartyRemove chiama RequestPartyRemoveMember. La risoluzione dipende dal ruolo del personaggio e del server corrente; l'elenco dei partecipanti non viene modificato in modo sincrono da questo comando.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartyRemove chiama RequestPartyRemoveMember. La risoluzione dipende dal ruolo del personaggio e del server corrente; l'elenco dei partecipanti non viene modificato in modo sincrono da questo comando.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la rimozione di un membro del gruppo da parte di serial.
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
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
