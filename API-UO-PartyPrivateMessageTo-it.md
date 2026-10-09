# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia un messaggio privato a un membro del gruppo.

## Sintassi esatta

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Parametri

- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `Msg` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartySay riceve Text(1) e Arg(0); GameActions.SayParty(text, serial) indirizza il messaggio allo serial trasmesso. L'ordine è prima ObjID, poi Msg.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Invia un messaggio privato a un membro del gruppo.

PartySay riceve Text(1) e Arg(0); GameActions.SayParty(text, serial) indirizza il messaggio allo serial trasmesso. L'ordine è prima ObjID, poi Msg.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay riceve Text(1) e Arg(0); GameActions.SayParty(text, serial) indirizza il messaggio allo serial trasmesso. L'ordine è prima ObjID, poi Msg.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartySay`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Invia un messaggio privato a un membro del gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Invia un messaggio privato a un membro del gruppo.

    # Invia un messaggio privato a un membro del gruppo.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Invia un messaggio privato a un membro del gruppo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Invia un messaggio privato a un membro del gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartySay riceve Text(1) e Arg(0); GameActions.SayParty(text, serial) indirizza il messaggio
    # trasmesso da serial. L'ordine è prima ObjID, poi Msg.

    # PartySay riceve Text(1) e Arg(0); GameActions.SayParty(text, serial) indirizza il messaggio allo serial trasmesso. L'ordine è prima ObjID, poi Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartySay riceve Text(1) e Arg(0); GameActions.SayParty(text, serial) indirizza il messaggio allo serial trasmesso. L'ordine è prima ObjID, poi Msg.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Invia un messaggio privato a un membro del gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID deve fare riferimento al membro del gruppo corretto
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
