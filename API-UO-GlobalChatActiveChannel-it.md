# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge ChatManager.CurrentChannelName.

## Sintassi esatta

```text
UO.GlobalChatActiveChannel() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String - CurrentChannelName o una riga vuota se il canale non è selezionato.

## Comportamento

- Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge ChatManager.CurrentChannelName.

Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.

String - CurrentChannelName o una riga vuota se il canale non è selezionato.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GlobalChatActiveChannel`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge ChatManager.CurrentChannelName.
#
# String - CurrentChannelName o una riga vuota se il canale non è selezionato.

Sub Main()
    # Legge ChatManager.CurrentChannelName.

    # Legge ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge ChatManager.CurrentChannelName.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge ChatManager.CurrentChannelName.
#
# String - CurrentChannelName o una riga vuota se il canale non è selezionato.

Sub Main()
    # Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; ingresso a
    # il canale stesso non viene eseguito.

    # Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge ChatManager.CurrentChannelName.
#
# String - CurrentChannelName o una riga vuota se il canale non è selezionato.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
