# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un invito per un personaggio a unirsi al gruppo.

## Sintassi esatta

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyInvite mette serial attraverso _manager.QueueTarget, quindi chiama RequestPartyInviteByTarget. Innanzitutto viene preparata la coda del target, quindi viene inviata la richiesta di invito.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede un invito per un personaggio a unirsi al gruppo.

PartyInvite mette serial attraverso _manager.QueueTarget, quindi chiama RequestPartyInviteByTarget. Innanzitutto viene preparata la coda del target, quindi viene inviata la richiesta di invito.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite mette serial attraverso _manager.QueueTarget, quindi chiama RequestPartyInviteByTarget. Innanzitutto viene preparata la coda del target, quindi viene inviata la richiesta di invito.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyInvite`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede un invito per un personaggio a unirsi al gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede un invito per un personaggio a unirsi al gruppo.

    # Richiede un invito per un personaggio a unirsi al gruppo.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede un invito per un personaggio a unirsi al gruppo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede un invito per un personaggio a unirsi al gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartyInvite mette serial attraverso _manager.QueueTarget, poi chiama
    # RequestPartyInviteByTarget. Prima viene preparata la coda del target, poi viene inviata la richiesta
    # inviti.

    # PartyInvite mette serial attraverso _manager.QueueTarget, quindi chiama RequestPartyInviteByTarget. Innanzitutto viene preparata la coda del target, quindi viene inviata la richiesta di invito.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartyInvite mette serial attraverso _manager.QueueTarget, quindi chiama RequestPartyInviteByTarget. Innanzitutto viene preparata la coda del target, quindi viene inviata la richiesta di invito.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede un invito per un personaggio a unirsi al gruppo.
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
        UO.InviteToParty(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
