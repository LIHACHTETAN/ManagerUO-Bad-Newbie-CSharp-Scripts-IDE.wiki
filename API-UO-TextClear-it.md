# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella il buffer della finestra di testo locale.

## Sintassi esatta

```text
UO.TextClear() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Pulisce _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TextClear

Cancella il buffer della finestra di testo locale.

Pulisce _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TextClear`.

#### 2. TextClear

Pulisce _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextClear`.

L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cancella il buffer della finestra di testo locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cancella il buffer della finestra di testo locale.

    # Cancella il buffer della finestra di testo locale.
    UO.TextClear()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella il buffer della finestra di testo locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cancella il buffer della finestra di testo locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Pulisce _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Chiuso
    # la finestra rimane chiusa. Il registro del client non viene cancellato.

    # Pulisce _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Pulisce _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cancella il buffer della finestra di testo locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # L'azione è un'interfaccia/buffer locale; messaggio di rete e server
    # nessuna conferma.

    # L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
