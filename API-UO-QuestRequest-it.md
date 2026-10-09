# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede il menu delle attività del server.

## Sintassi esatta

```text
UO.QuestRequest() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- QuestRequest trasmette GameActions.RequestQuestMenu(_world) al flusso del gioco. Il team non legge né crea attività.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede il menu delle attività del server.

QuestRequest trasmette GameActions.RequestQuestMenu(_world) al flusso del gioco. Il team non legge né crea attività.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest trasmette GameActions.RequestQuestMenu(_world) al flusso del gioco. Il team non legge né crea attività.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `QuestRequest`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede il menu delle attività del server.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede il menu delle attività del server.

    # Richiede il menu delle attività del server.
    UO.QuestRequest()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede il menu delle attività del server.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede il menu delle attività del server.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # QuestRequest trasmette GameActions.RequestQuestMenu(_world) al flusso del gioco. La squadra non legge
    # e non crea attività.

    # QuestRequest trasmette GameActions.RequestQuestMenu(_world) al flusso del gioco. Il team non legge né crea attività.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- QuestRequest trasmette GameActions.RequestQuestMenu(_world) al flusso del gioco. Il team non legge né crea attività.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede il menu delle attività del server.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
