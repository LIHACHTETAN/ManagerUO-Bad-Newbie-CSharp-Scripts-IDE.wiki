# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge una riga a una finestra di testo locale e la apre.

## Sintassi esatta

```text
UO.TextPrint(text:String) -> Unit
```

## Parametri

- `text` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Quando il limite è MaxTextWindowLines=2000, cancella le vecchie righe, quindi aggiunge text o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print in un diario e non è un discorso al server.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TextPrint

Aggiunge una riga a una finestra di testo locale e la apre.

Quando il limite è MaxTextWindowLines=2000, cancella le vecchie righe, quindi aggiunge text o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print in un diario e non è un discorso al server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TextPrint`.

#### 2. TextPrint

Quando il limite è MaxTextWindowLines=2000, cancella le vecchie righe, quindi aggiunge text o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print in un diario e non è un discorso al server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextPrint`.

L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Aggiunge una riga a una finestra di testo locale e la apre.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Aggiunge una riga a una finestra di testo locale e la apre.

    # Aggiunge una riga a una finestra di testo locale e la apre.
    UO.TextPrint("Example")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Aggiunge una riga a una finestra di testo locale e la apre.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Aggiunge una riga a una finestra di testo locale e la apre.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Se il limite è MaxTextWindowLines=2000, cancella le vecchie righe, quindi aggiunge text o svuota
    # linea, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print in una rivista e nemmeno in un discorso
    # servitore.

    # Quando il limite è MaxTextWindowLines=2000, cancella le vecchie righe, quindi aggiunge text o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print in un diario e non è un discorso al server.
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Quando il limite è MaxTextWindowLines=2000, cancella le vecchie righe, quindi aggiunge text o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print in un diario e non è un discorso al server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Aggiunge una riga a una finestra di testo locale e la apre.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # L'azione è un'interfaccia/buffer locale; messaggio di rete e server
    # nessuna conferma.

    # L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
