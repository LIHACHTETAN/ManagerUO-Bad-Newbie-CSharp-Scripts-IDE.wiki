# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa il testo del carattere profile noto.

## Sintassi esatta

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Parametri

- `mobile` — serial/alias opzionale. Senza discussione - "lasttarget". Questo non è un profilo di impostazioni ClassicUO locale.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama GetProfile, poi SystemMessage. Bridge.GetProfile invia RequestProfile, quindi controlla CharacterPanels.Profile.CurrentText fino a 3 secondi con pause 25 ms. Il testo già esistente può essere restituito immediatamente; con timeout visualizza un messaggio e restituisce una riga vuota. Questo comando stampa il testo ma non lo restituisce.
- Per il valore String utilizzare UO.GetProfile. La presenza di testo non è una prova dell'avvenuta ridenominazione o dello stato del personaggio.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Stampa il testo del carattere profile noto.

ExecuteLegacyManualAlias chiama GetProfile, poi SystemMessage. Bridge.GetProfile invia RequestProfile, quindi controlla CharacterPanels.Profile.CurrentText fino a 3 secondi con pause 25 ms. Il testo già esistente può essere restituito immediatamente; con timeout visualizza un messaggio e restituisce una riga vuota. Questo comando stampa il testo ma non lo restituisce.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias chiama GetProfile, poi SystemMessage. Bridge.GetProfile invia RequestProfile, quindi controlla CharacterPanels.Profile.CurrentText fino a 3 secondi con pause 25 ms. Il testo già esistente può essere restituito immediatamente; con timeout visualizza un messaggio e restituisce una riga vuota. Questo comando stampa il testo ma non lo restituisce.

Per il valore String utilizzare UO.GetProfile. La presenza di testo non è una prova dell'avvenuta ridenominazione o dello stato del personaggio.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetProfile`.

#### 3. GetProfile

Per il valore String utilizzare UO.GetProfile. La presenza di testo non è una prova dell'avvenuta ridenominazione o dello stato del personaggio.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetProfile`.

Per il valore String utilizzare UO.GetProfile. La presenza di testo non è una prova dell'avvenuta ridenominazione o dello stato del personaggio.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Stampa il testo del carattere profile noto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Stampa il testo del carattere profile noto.

    # Stampa il testo del carattere profile noto.
    UO.ReqProfile()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stampa il testo del carattere profile noto.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Stampa il testo del carattere profile noto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama GetProfile, poi SystemMessage. Bridge.GetProfile
    # invia RequestProfile, poi fino a 3 secondi controlla CharacterPanels.Profile.CurrentText con
    # fa una pausa 25 ms. Il testo già esistente può essere restituito immediatamente; quando timeout visualizza un messaggio e dà
    # riga vuota. Questo comando stampa il testo ma non lo restituisce.

    # ExecuteLegacyManualAlias chiama GetProfile, poi SystemMessage. Bridge.GetProfile invia RequestProfile, quindi controlla CharacterPanels.Profile.CurrentText fino a 3 secondi con pause 25 ms. Il testo già esistente può essere restituito immediatamente; con timeout visualizza un messaggio e restituisce una riga vuota. Questo comando stampa il testo ma non lo restituisce.
    UO.ReqProfile("self")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama GetProfile, poi SystemMessage. Bridge.GetProfile invia RequestProfile, quindi controlla CharacterPanels.Profile.CurrentText fino a 3 secondi con pause 25 ms. Il testo già esistente può essere restituito immediatamente; con timeout visualizza un messaggio e restituisce una riga vuota. Questo comando stampa il testo ma non lo restituisce.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Stampa il testo del carattere profile noto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Per il valore String utilizzare UO.GetProfile. La presenza del testo non costituisce una prova
    # ridenominazione riuscita o stato del personaggio.

    # Per il valore String utilizzare UO.GetProfile. La presenza di testo non è una prova dell'avvenuta ridenominazione o dello stato del personaggio.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Per il valore String utilizzare UO.GetProfile. La presenza di testo non è una prova dell'avvenuta ridenominazione o dello stato del personaggio.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
