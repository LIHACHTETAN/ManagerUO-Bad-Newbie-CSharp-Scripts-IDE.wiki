# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede al personaggio corrente di lasciare il gruppo.

## Sintassi esatta

```text
UO.PartyLeave() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyLeave in presenza di Player provoca GameActions.RequestPartyQuit(_world.Player); senza Player non invia nulla.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede al personaggio corrente di lasciare il gruppo.

PartyLeave in presenza di Player provoca GameActions.RequestPartyQuit(_world.Player); senza Player non invia nulla.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave in presenza di Player provoca GameActions.RequestPartyQuit(_world.Player); senza Player non invia nulla.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyLeave`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede al personaggio corrente di lasciare il gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede al personaggio corrente di lasciare il gruppo.

    # Richiede al personaggio corrente di lasciare il gruppo.
    UO.PartyLeave()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede al personaggio corrente di lasciare il gruppo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede al personaggio corrente di lasciare il gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartyLeave in presenza di Player provoca GameActions.RequestPartyQuit(_world.Player); senza Player
    # non invia nulla.

    # PartyLeave in presenza di Player provoca GameActions.RequestPartyQuit(_world.Player); senza Player non invia nulla.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartyLeave in presenza di Player provoca GameActions.RequestPartyQuit(_world.Player); senza Player non invia nulla.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede al personaggio corrente di lasciare il gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
