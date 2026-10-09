# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la finestra delle virtù di un personaggio.

## Sintassi esatta

```text
UO.ReqVirtuesGump() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- RequestVirtuesGump con Player evoca ReplyGump con il carattere gumpID=0x1CD, button=1 e serial. Senza Player non c'è richiesta.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede la finestra delle virtù di un personaggio.

RequestVirtuesGump con Player evoca ReplyGump con il carattere gumpID=0x1CD, button=1 e serial. Senza Player non c'è richiesta.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump con Player evoca ReplyGump con il carattere gumpID=0x1CD, button=1 e serial. Senza Player non c'è richiesta.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequestVirtuesGump`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede la finestra delle virtù di un personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la finestra delle virtù di un personaggio.

    # Richiede la finestra delle virtù di un personaggio.
    UO.ReqVirtuesGump()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la finestra delle virtù di un personaggio.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la finestra delle virtù di un personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # RequestVirtuesGump con Player chiama ReplyGump con gumpID=0x1CD, button=1 e serial
    # carattere. Senza Player non c'è richiesta.

    # RequestVirtuesGump con Player evoca ReplyGump con il carattere gumpID=0x1CD, button=1 e serial. Senza Player non c'è richiesta.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- RequestVirtuesGump con Player evoca ReplyGump con il carattere gumpID=0x1CD, button=1 e serial. Senza Player non c'è richiesta.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la finestra delle virtù di un personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
