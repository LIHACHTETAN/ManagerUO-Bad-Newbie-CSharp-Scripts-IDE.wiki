# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Chiude la finestra di testo locale, salvando il buffer.

## Sintassi esatta

```text
UO.TextClose() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Specifica _textWindowOpen=false e Dispose di un YokoTextWindowGump esistente. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TextClose

Chiude la finestra di testo locale, salvando il buffer.

Specifica _textWindowOpen=false e Dispose di un YokoTextWindowGump esistente. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TextClose`.

#### 2. TextClose

Specifica _textWindowOpen=false e Dispose di un YokoTextWindowGump esistente. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextClose`.

L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Chiude la finestra di testo locale, salvando il buffer.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Chiude la finestra di testo locale, salvando il buffer.

    # Chiude la finestra di testo locale, salvando il buffer.
    UO.TextClose()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Chiude la finestra di testo locale, salvando il buffer.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Chiude la finestra di testo locale, salvando il buffer.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Specifica _textWindowOpen=false e Dispose di un YokoTextWindowGump esistente. Elenco _textWindow no
    # cancellato; TextOpen mostrerà nuovamente le sue linee.

    # Specifica _textWindowOpen=false e Dispose di un YokoTextWindowGump esistente. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Specifica _textWindowOpen=false e Dispose di un YokoTextWindowGump esistente. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Chiude la finestra di testo locale, salvando il buffer.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # L'azione è un'interfaccia/buffer locale; messaggio di rete e server
    # nessuna conferma.

    # L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
