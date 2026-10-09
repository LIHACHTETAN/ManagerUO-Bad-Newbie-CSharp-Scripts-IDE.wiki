# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richieste di lasciare il canale di chat globale.

## Sintassi esatta

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richieste di lasciare il canale di chat globale.

GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GlobalChatLeave`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richieste di lasciare il canale di chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richieste di lasciare il canale di chat globale.

    # Richieste di lasciare il canale di chat globale.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richieste di lasciare il canale di chat globale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richieste di lasciare il canale di chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà successivamente
    # elaborazione dei dati della chat.

    # GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richieste di lasciare il canale di chat globale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
