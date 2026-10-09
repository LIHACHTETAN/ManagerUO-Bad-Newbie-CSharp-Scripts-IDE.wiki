# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Accetta l'invito salvato al gruppo.

## Sintassi esatta

```text
UO.PartyAcceptInvite() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyAcceptInvite se Party.Inviter è diverso da zero, invia RequestPartyAccept, assegna localmente Leader=Inviter e cancella Inviter. Senza invito non c'è azione.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Accetta l'invito salvato al gruppo.

PartyAcceptInvite se Party.Inviter è diverso da zero, invia RequestPartyAccept, assegna localmente Leader=Inviter e cancella Inviter. Senza invito non c'è azione.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite se Party.Inviter è diverso da zero, invia RequestPartyAccept, assegna localmente Leader=Inviter e cancella Inviter. Senza invito non c'è azione.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyAcceptInvite`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Accetta l'invito salvato al gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Accetta l'invito salvato al gruppo.

    # Accetta l'invito salvato al gruppo.
    UO.PartyAcceptInvite()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Accetta l'invito salvato al gruppo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Accetta l'invito salvato al gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartyAcceptInvite se Party.Inviter è diverso da zero invia RequestPartyAccept, localmente
    # assegna Leader=Inviter e cancella Inviter. Senza invito non c'è azione.

    # PartyAcceptInvite se Party.Inviter è diverso da zero, invia RequestPartyAccept, assegna localmente Leader=Inviter e cancella Inviter. Senza invito non c'è azione.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartyAcceptInvite se Party.Inviter è diverso da zero, invia RequestPartyAccept, assegna localmente Leader=Inviter e cancella Inviter. Senza invito non c'è azione.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Accetta l'invito salvato al gruppo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
