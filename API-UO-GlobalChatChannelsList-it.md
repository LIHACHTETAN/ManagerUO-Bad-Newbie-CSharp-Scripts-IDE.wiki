# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).

## Sintassi esatta

```text
UO.GlobalChatChannelsList() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array righe di nomi di canali, ordinate per nome. Una tabella locale vuota produce un array vuoto.

## Comportamento

- Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).

Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.

Array righe di nomi di canali, ordinate per nome. Una tabella locale vuota produce un array vuoto.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GlobalChatChannels`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array righe di nomi di canali, ordinate per nome. Una tabella locale vuota produce una tabella vuota
# matrice.

Sub Main()
    # Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).

    # Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).

### Opzione esplicita

```vb
# Opzione esplicita
#
# Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array righe di nomi di canali, ordinate per nome. Una tabella locale vuota produce una tabella vuota
# matrice.

Sub Main()
    # Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name). L'elenco è noto al cliente e
    # potrebbe non essere completato fino all'aggiornamento del server.

    # Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Bridge restituisce ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array righe di nomi di canali, ordinate per nome. Una tabella locale vuota produce una tabella vuota
# matrice.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
