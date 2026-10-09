# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede l'ingresso nel canale di chat globale.

## Sintassi esatta

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## Parametri

- `ChName` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Invia Send_ChatJoinCommand con il nome del canale passato. La presenza di un canale e il permesso di entrare sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede l'ingresso nel canale di chat globale.

Invia Send_ChatJoinCommand con il nome del canale passato. La presenza di un canale e il permesso di entrare sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

Invia Send_ChatJoinCommand con il nome del canale passato. La presenza di un canale e il permesso di entrare sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GlobalChatJoin`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede l'ingresso nel canale di chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede l'ingresso nel canale di chat globale.

    # Richiede l'ingresso nel canale di chat globale.
    UO.GlobalChatJoinChannel("General")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede l'ingresso nel canale di chat globale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede l'ingresso nel canale di chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Invia Send_ChatJoinCommand con il nome del canale passato. Disponibilità del canale e autorizzazione all'ingresso
    # definisce il server. Il nome del canale attivo locale viene letto separatamente.

    # Invia Send_ChatJoinCommand con il nome del canale passato. La presenza di un canale e il permesso di entrare sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Invia Send_ChatJoinCommand con il nome del canale passato. La presenza di un canale e il permesso di entrare sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede l'ingresso nel canale di chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    SendText("General")
End Sub

Sub SendText(message)
    # L'esempio salta la riga vuota qui, non API
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
