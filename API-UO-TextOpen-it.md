# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Apre una finestra di testo locale.

## Sintassi esatta

```text
UO.TextOpen() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Salva _textWindowOpen=true e chiama YokoTextWindowGump.Show con l'attuale _textWindow. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TextOpen

Apre una finestra di testo locale.

Salva _textWindowOpen=true e chiama YokoTextWindowGump.Show con l'attuale _textWindow. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TextOpen`.

#### 2. TextOpen

Salva _textWindowOpen=true e chiama YokoTextWindowGump.Show con l'attuale _textWindow. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextOpen`.

L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Apre una finestra di testo locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Apre una finestra di testo locale.

    # Apre una finestra di testo locale.
    UO.TextOpen()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Apre una finestra di testo locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Apre una finestra di testo locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Salva _textWindowOpen=true e chiama YokoTextWindowGump.Show con l'attuale _textWindow. Buffer
    # non pulito; alla riapertura vengono visualizzate le righe accumulate.

    # Salva _textWindowOpen=true e chiama YokoTextWindowGump.Show con l'attuale _textWindow. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva _textWindowOpen=true e chiama YokoTextWindowGump.Show con l'attuale _textWindow. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Apre una finestra di testo locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # L'azione è un'interfaccia/buffer locale; messaggio di rete e server
    # nessuna conferma.

    # L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
