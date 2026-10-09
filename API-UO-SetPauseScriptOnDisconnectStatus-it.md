# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.

## Sintassi esatta

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Parametri

- `Value` — 0 si spegne; qualsiasi numero intero diverso da zero include.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SetPauseScriptOnDisconnectStatus imposta _manager.PauseScriptsOnDisconnect = enabled != 0. Gli script già in esecuzione non ricevono il comando PauseResumeScript qui.
- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.

SetPauseScriptOnDisconnectStatus imposta _manager.PauseScriptsOnDisconnect = enabled != 0. Gli script già in esecuzione non ricevono il comando PauseResumeScript qui.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus imposta _manager.PauseScriptsOnDisconnect = enabled != 0. Gli script già in esecuzione non ricevono il comando PauseResumeScript qui.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetPauseScriptOnDisconnectStatus`.

Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.

    # Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # SetPauseScriptOnDisconnectStatus imposta _manager.PauseScriptsOnDisconnect = enabled != 0. Già
    # gli script in esecuzione non ricevono il comando PauseResumeScript qui.

    # SetPauseScriptOnDisconnectStatus imposta _manager.PauseScriptsOnDisconnect = enabled != 0. Gli script già in esecuzione non ricevono il comando PauseResumeScript qui.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- SetPauseScriptOnDisconnectStatus imposta _manager.PauseScriptsOnDisconnect = enabled != 0. Gli script già in esecuzione non ricevono il comando PauseResumeScript qui.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Modifica la regola per cui gli script vengono messi in pausa quando la connessione viene persa.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non lo è
    # conferma l'elaborazione da parte del server.

    # Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode viene passato come argomento separato
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
