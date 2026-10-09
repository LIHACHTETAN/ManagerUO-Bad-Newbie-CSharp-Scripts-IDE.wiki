# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede il menu di aiuto del server.

## Sintassi esatta

```text
UO.HelpRequest() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteClientApiCompatibility chiama HelpRequest, che trasmette GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede il menu di aiuto del server.

ExecuteClientApiCompatibility chiama HelpRequest, che trasmette GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility chiama HelpRequest, che trasmette GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `HelpRequest`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede il menu di aiuto del server.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede il menu di aiuto del server.

    # Richiede il menu di aiuto del server.
    UO.HelpRequest()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede il menu di aiuto del server.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede il menu di aiuto del server.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteClientApiCompatibility chiama HelpRequest, che trasmette tramite Invoke
    # GameActions.RequestHelp. Il contenuto del menu è determinato dal server.

    # ExecuteClientApiCompatibility chiama HelpRequest, che trasmette GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility chiama HelpRequest, che trasmette GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede il menu di aiuto del server.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
