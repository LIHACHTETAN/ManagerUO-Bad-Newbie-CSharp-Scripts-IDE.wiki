# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia un messaggio all'intero gruppo.

## Sintassi esatta

```text
UO.PartySay(Msg:Any) -> Unit
```

## Parametri

- `Msg` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Chiama GameActions.SayParty(text, 0). Zero serial significa messaggio di gruppo; la composizione del gruppo e la consegna sono determinate dal server.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Invia un messaggio all'intero gruppo.

Chiama GameActions.SayParty(text, 0). Zero serial significa messaggio di gruppo; la composizione del gruppo e la consegna sono determinate dal server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartySay

Chiama GameActions.SayParty(text, 0). Zero serial significa messaggio di gruppo; la composizione del gruppo e la consegna sono determinate dal server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartySay`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Invia un messaggio all'intero gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Invia un messaggio all'intero gruppo.

    # Invia un messaggio all'intero gruppo.
    UO.PartySay("Ready")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Invia un messaggio all'intero gruppo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Invia un messaggio all'intero gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Chiama GameActions.SayParty(text, 0). Zero serial significa messaggio di gruppo; composizione
    # i gruppi e la consegna sono determinati dal server.

    # Chiama GameActions.SayParty(text, 0). Zero serial significa messaggio di gruppo; la composizione del gruppo e la consegna sono determinate dal server.
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Chiama GameActions.SayParty(text, 0). Zero serial significa messaggio di gruppo; la composizione del gruppo e la consegna sono determinate dal server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Invia un messaggio all'intero gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    SendText("Ready")
End Sub

Sub SendText(message)
    # L'esempio salta la riga vuota qui, non API
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
