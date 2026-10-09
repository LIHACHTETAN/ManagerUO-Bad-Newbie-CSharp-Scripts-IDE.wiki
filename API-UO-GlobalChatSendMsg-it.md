# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia un messaggio alla chat globale.

## Sintassi esatta

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## Parametri

- `MsgText` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Invia Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Invia un messaggio alla chat globale.

Invia Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

Invia Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GlobalChatSend`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Invia un messaggio alla chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Invia un messaggio alla chat globale.

    # Invia un messaggio alla chat globale.
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Invia un messaggio alla chat globale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Invia un messaggio alla chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Invia Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat
    # cliente/server; la squadra non sceglie il canale stesso.

    # Invia Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Invia Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Invia un messaggio alla chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    SendText("Hello")
End Sub

Sub SendText(message)
    # L'esempio salta la riga vuota qui, non API
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
