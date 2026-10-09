# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rifiuta un invito di gruppo salvato.

## Sintassi esatta

```text
UO.PartyDeclineInvite() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Rifiuta un invito di gruppo salvato.

PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyDeclineInvite`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Rifiuta un invito di gruppo salvato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Rifiuta un invito di gruppo salvato.

    # Rifiuta un invito di gruppo salvato.
    UO.PartyDeclineInvite()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rifiuta un invito di gruppo salvato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Rifiuta un invito di gruppo salvato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter.
    # Senza invito non c'è azione.

    # PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartyDeclineInvite se Party.Inviter è diverso da zero, invia Send_PartyDecline e cancella Inviter. Senza invito non c'è azione.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Rifiuta un invito di gruppo salvato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
