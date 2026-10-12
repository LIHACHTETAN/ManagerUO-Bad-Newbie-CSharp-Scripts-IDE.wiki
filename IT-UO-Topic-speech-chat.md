[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Discorso e chat

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Discorso dei personaggi, emozioni, canali di chat e filtri. La stampa locale dei messaggi nel client si trova in Client UI.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Say | [UO.Say](IT-UO-Topic-speech-chat#uo-say) |
| SayU | [UO.SayU](IT-UO-Topic-speech-chat#uo-sayu) |
| UOSay | [UO.UOSay](IT-UO-Topic-speech-chat#uo-uosay) |
| Emote | [UO.EmoteAction](IT-UO-Topic-speech-chat#uo-emoteaction) · [UO.Bow](IT-UO-Topic-speech-chat#uo-bow) · [UO.Salute](IT-UO-Topic-speech-chat#uo-salute) |
| Speech Filters | [UO.FilterSpeech](IT-UO-Topic-speech-chat#uo-filterspeech) |
| Global Chat | [UO.GlobalChatSendMsg](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) · [UO.GlobalChatActiveChannel](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) |
| Channels | [UO.GlobalChatChannelsList](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) |
| Ignore Users | [UO.AddChatUserIgnore](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](IT-UO-Topic-speech-chat#uo-clearchatuserignore) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Discorso

[UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.SayU](IT-UO-Topic-speech-chat#uo-sayu) · [UO.UOSay](IT-UO-Topic-speech-chat#uo-uosay) · [UO.UOSayColor](IT-UO-Topic-speech-chat#uo-uosaycolor) · [UO.Msg](IT-UO-Topic-speech-chat#uo-msg) · [UO.UOAMessage](IT-UO-Topic-speech-chat#uo-uoamessage) · [UO.FixTalk](IT-UO-Topic-speech-chat#uo-fixtalk)

### Emozione

[UO.Bow](IT-UO-Topic-speech-chat#uo-bow) · [UO.Salute](IT-UO-Topic-speech-chat#uo-salute) · [UO.EmoteAction](IT-UO-Topic-speech-chat#uo-emoteaction)

### Filtri/Canali

[UO.FilterSpeech](IT-UO-Topic-speech-chat#uo-filterspeech) · [UO.AddChatUserIgnore](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](IT-UO-Topic-speech-chat#uo-clearchatuserignore) · [UO.GlobalChatActiveChannel](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) · [UO.GlobalChatChannelsList](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) · [UO.GlobalChatSendMsg](IT-UO-Topic-speech-chat#uo-globalchatsendmsg)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Say

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-speech-chat#uo-say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-speech-chat#uo-globalchatsendmsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```

## Riferimento completo dei comandi

---

<a name="uo-addchatuserignore"></a>
## UO.AddChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-addchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-addchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-addchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-addchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-addchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-addchatuserignore)

<a name="uo-addchatuserignore-firme-c"></a>
### Firme C#

```csharp
void UO.AddChatUserIgnore(object? userName);
```

Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.

<a name="uo-addchatuserignore-parametri"></a>
### Parametri

- `userName` è il nome del mittente del registro. Un valore vuoto o contenente spazi viene ignorato; gli spazi sul bordo vengono rimossi.

<a name="uo-addchatuserignore-valore-restituito"></a>
### Valore restituito

`void`. Il comando non restituisce un'aggiunta riuscita.

<a name="uo-addchatuserignore-comportamento"></a>
### Comportamento

- Il confronto dei nomi del mittente non fa distinzione tra maiuscole e minuscole. I messaggi provenienti da un nome corrispondente vengono nascosti da un filtro di registro locale; Questo non blocca un giocatore sul server. `UO.ClearChatUserIgnore()` cancella l'intero elenco locale dei nomi. La cancellazione del filtro non ripristina i record che sono già stati esclusi dalla visualizzazione.

<a name="uo-addchatuserignore-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-addchatuserignore-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-1-nascondi-le-nuove-voci-di-registro-con-questo-nome-nel-tenant-corrente---sceneggiatura-diretta"></a>
#### 1. Nascondi le nuove voci di registro con questo nome nel tenant corrente. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-2-passa-il-nome-tramite-una-variabile-stringa---funzione-di-script"></a>
#### 2. Passa il nome tramite una variabile stringa. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa il nome tramite una variabile stringa.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="uo-addchatuserignore-3-aggiungi-due-nomi-al-filtro-locale-la-chiamata-non-li-blocca-sul-server---lezione-di-sceneggiatura"></a>
#### 3. Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addchatuserignore-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**Parametri:** `userName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](IT-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bow"></a>
## UO.Bow

[Українська](UO-Topic-speech-chat#uo-bow) · [Русский](RU-UO-Topic-speech-chat#uo-bow) · [English](EN-UO-Topic-speech-chat#uo-bow) · [Deutsch](DE-UO-Topic-speech-chat#uo-bow) · [Français](FR-UO-Topic-speech-chat#uo-bow) · [Italiano](IT-UO-Topic-speech-chat#uo-bow) · [Español](ES-UO-Topic-speech-chat#uo-bow) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-bow) · [日本語](JA-UO-Topic-speech-chat#uo-bow) · [한국어](KO-UO-Topic-speech-chat#uo-bow)

<a name="uo-bow-firme-c"></a>
### Firme C#

```csharp
void UO.Bow();
```

Invia l'azione del personaggio dell'arco tramite GameActions.EmoteAction.

<a name="uo-bow-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-bow-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-bow-comportamento"></a>
### Comportamento

- Questa è l'animazione/azione del personaggio. Il comando non restituisce una conferma del server e non attende il completamento dell'animazione.

<a name="uo-bow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-bow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="uo-bow-1-arco---sceneggiatura-diretta"></a>
#### 1. Arco - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Invia un inchino.

```csharp
UO.Bow();
```

<a name="uo-bow-2-inchinarsi-durante-la-connessione---funzione-script"></a>
#### 2. Inchinarsi durante la connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il controllo della connessione precede l'invio dell'azione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bow-3-procedura-hello---classe-di-script"></a>
#### 3. Procedura Hello - Classe di script

**Parametri e flusso di esecuzione:**

- La procedura completamente dichiarata invia la stessa azione.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bow-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](IT-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-clearchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-clearchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-clearchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-clearchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-clearchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-clearchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-clearchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-clearchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

<a name="uo-clearchatuserignore-firme-c"></a>
### Firme C#

```csharp
void UO.ClearChatUserIgnore();
```

Rimuove tutti i filtri del nome mittente senza distinzione tra maiuscole e minuscole JournalManager.

<a name="uo-clearchatuserignore-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-clearchatuserignore-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-clearchatuserignore-comportamento"></a>
### Comportamento

- La rimozione dei filtri non elimina le voci della cronologia né annulla i filtri di testo AddJournalIgnore.

<a name="uo-clearchatuserignore-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clearchatuserignore-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-1-stato-chiaro-sceneggiatura-diretta"></a>
#### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Rimuove tutti i filtri del nome mittente senza distinzione tra maiuscole e minuscole JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-2-cancella-dopo-linstallazione---funzione-script"></a>
#### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Riabilitare la visualizzazione dei messaggi per conto del Fornitore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="uo-clearchatuserignore-3-rieliminazione-classe-di-script"></a>
#### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearchatuserignore-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](IT-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emoteaction"></a>
## UO.EmoteAction

[Українська](UO-Topic-speech-chat#uo-emoteaction) · [Русский](RU-UO-Topic-speech-chat#uo-emoteaction) · [English](EN-UO-Topic-speech-chat#uo-emoteaction) · [Deutsch](DE-UO-Topic-speech-chat#uo-emoteaction) · [Français](FR-UO-Topic-speech-chat#uo-emoteaction) · [Italiano](IT-UO-Topic-speech-chat#uo-emoteaction) · [Español](ES-UO-Topic-speech-chat#uo-emoteaction) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-emoteaction) · [日本語](JA-UO-Topic-speech-chat#uo-emoteaction) · [한국어](KO-UO-Topic-speech-chat#uo-emoteaction)

<a name="uo-emoteaction-firme-c"></a>
### Firme C#

```csharp
void UO.EmoteAction(object? action);
```

Invia il nome della stringa di azione/animazione del carattere a GameActions.EmoteAction.

<a name="uo-emoteaction-parametri"></a>
### Parametri

- `action` - Nome dell'azione, come inchino o saluto; convertito in string. Il riconoscimento dell'azione viene eseguito da GameActions.

<a name="uo-emoteaction-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-emoteaction-comportamento"></a>
### Comportamento

- Questa è un'azione di carattere, non stampare una frase su una rivista. Il comando non restituisce una conferma del server e non attende l'animazione.

<a name="uo-emoteaction-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-emoteaction-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-1-arco---sceneggiatura-diretta"></a>
#### 1. Arco - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il nome dell'azione è arco.

```csharp
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-2-benvenuto-funzione-dello-script"></a>
#### 2. Benvenuto: funzione dello script

**Parametri e flusso di esecuzione:**

- Il nome dell'azione salute viene passato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="uo-emoteaction-3-nome-dalla-variabile---classe-di-script"></a>
#### 3. Nome dalla variabile - classe di script

**Parametri e flusso di esecuzione:**

- La stringa dell'azione viene passata senza assegnare una destinazione dell'oggetto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emoteaction-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Parametri:** `action` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](IT-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterspeech"></a>
## UO.FilterSpeech

[Українська](UO-Topic-speech-chat#uo-filterspeech) · [Русский](RU-UO-Topic-speech-chat#uo-filterspeech) · [English](EN-UO-Topic-speech-chat#uo-filterspeech) · [Deutsch](DE-UO-Topic-speech-chat#uo-filterspeech) · [Français](FR-UO-Topic-speech-chat#uo-filterspeech) · [Italiano](IT-UO-Topic-speech-chat#uo-filterspeech) · [Español](ES-UO-Topic-speech-chat#uo-filterspeech) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-filterspeech) · [日本語](JA-UO-Topic-speech-chat#uo-filterspeech) · [한국어](KO-UO-Topic-speech-chat#uo-filterspeech)

<a name="uo-filterspeech-firme-c"></a>
### Firme C#

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Abilita o disabilita il filtro vocale del client.

<a name="uo-filterspeech-parametri"></a>
### Parametri

- `enabled` — Valore opzionale: senza argomento, il filtro è attivato; 0 si spegne, l'int diverso da zero si accende.

<a name="uo-filterspeech-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-filterspeech-comportamento"></a>
### Comportamento

- Scrive il flag normalizzato nello stato di runtime e lo passa al gestore. Il filtro influisce sull'elaborazione del client; gli eventi del server e altre impostazioni del registro rimangono separati.

<a name="uo-filterspeech-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-filterspeech-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="uo-filterspeech-1-abilita-senza-argomento---script-diretto"></a>
#### 1. Abilita senza argomento - script diretto

**Parametri e flusso di esecuzione:**

- Un numero zero di argomenti significa includere, non leggere.

```csharp
UO.FilterSpeech();
```

<a name="uo-filterspeech-2-disattiva---funzione-script"></a>
#### 2. Disattiva - funzione script

**Parametri e flusso di esecuzione:**

- Un 0 esplicito disattiva il filtro client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="uo-filterspeech-3-attiva-e-disattiva---classe-di-script"></a>
#### 3. Attiva e disattiva - Classe di script

**Parametri e flusso di esecuzione:**

- Il filtro si accende e ritorna chiaramente allo stato spento.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterspeech-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](IT-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**Parametri:** `enabled` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](IT-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fixtalk"></a>
## UO.FixTalk

[Українська](UO-Topic-speech-chat#uo-fixtalk) · [Русский](RU-UO-Topic-speech-chat#uo-fixtalk) · [English](EN-UO-Topic-speech-chat#uo-fixtalk) · [Deutsch](DE-UO-Topic-speech-chat#uo-fixtalk) · [Français](FR-UO-Topic-speech-chat#uo-fixtalk) · [Italiano](IT-UO-Topic-speech-chat#uo-fixtalk) · [Español](ES-UO-Topic-speech-chat#uo-fixtalk) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-fixtalk) · [日本語](JA-UO-Topic-speech-chat#uo-fixtalk) · [한국어](KO-UO-Topic-speech-chat#uo-fixtalk)

<a name="uo-fixtalk-firme-c"></a>
### Firme C#

```csharp
void UO.FixTalk();
```

Stampa un avviso che la patch del client nativo legacy FixTalk non è richiesta da ClassicUO.

<a name="uo-fixtalk-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-fixtalk-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-fixtalk-comportamento"></a>
### Comportamento

- Il ramo ExecuteLegacyManualAlias chiama solo SystemMessage. Non corregge il movimento, la voce, i contenitori o il protocollo di rete.

<a name="uo-fixtalk-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-fixtalk-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FixTalk");
UO.FixTalk();
```

<a name="uo-fixtalk-1-avviso-di-compatibilità---script-diretto"></a>
#### 1. Avviso di compatibilità - Script diretto

**Parametri e flusso di esecuzione:**

- Il messaggio descrive la mancata necessità della vecchia patch.

```csharp
UO.FixTalk();
```

<a name="uo-fixtalk-2-procedura-di-chiamata---funzione-script"></a>
#### 2. Procedura di chiamata - funzione script

**Parametri e flusso di esecuzione:**

- La procedura di compatibilità non modifica il mondo di gioco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

<a name="uo-fixtalk-3-continuazione-dello-script---classe-di-script"></a>
#### 3. Continuazione dello script - Classe di script

**Parametri e flusso di esecuzione:**

- Dopo il messaggio diagnostico, l'esecuzione continua.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fixtalk-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-fixtalk-uofixtalk--uofixtalk"></a>
#### `UO.FixTalk()` — `UO.FixTalk()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-0#helper-0801ea8753b9905a).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatactivechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatactivechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatactivechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatactivechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatactivechannel)

<a name="uo-globalchatactivechannel-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Legge ChatManager.CurrentChannelName.

<a name="uo-globalchatactivechannel-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-globalchatactivechannel-valore-restituito"></a>
### Valore restituito

string - CurrentChannelName o una riga vuota se il canale non è selezionato.

<a name="uo-globalchatactivechannel-comportamento"></a>
### Comportamento

- Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-globalchatactivechannel-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-globalchatactivechannel-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatactivechannel-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="uo-globalchatactivechannel-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Legge ChatManager.CurrentChannelName. Riga vuota: nessun nome, nessun codice di errore; il canale stesso non viene inserito.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatactivechannel-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatactivechannel-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](IT-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[Українська](UO-Topic-speech-chat#uo-globalchatchannelslist) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatchannelslist) · [English](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Français](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Español](ES-UO-Topic-speech-chat#uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatchannelslist) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatchannelslist) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatchannelslist)

<a name="uo-globalchatchannelslist-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GlobalChatChannelsList();
```

Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome).

<a name="uo-globalchatchannelslist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-globalchatchannelslist-valore-restituito"></a>
### Valore restituito

Matrice di stringhe di nomi di canale, ordinate per nome. Una tabella locale vuota produce un array vuoto.

<a name="uo-globalchatchannelslist-comportamento"></a>
### Comportamento

- Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-globalchatchannelslist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-globalchatchannelslist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatchannelslist-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="uo-globalchatchannelslist-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Il bridge restituisce ChatManager.Channels.Keys.OrderBy(nome => nome). L'elenco è noto al client e potrebbe non essere completo fino all'aggiornamento del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatchannelslist-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatchannelslist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](IT-Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[Українська](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel)

<a name="uo-globalchatjoinchannel-firme-c"></a>
### Firme C#

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

Richiede l'ingresso nel canale di chat globale.

<a name="uo-globalchatjoinchannel-parametri"></a>
### Parametri

- `chName` - Testo fino a ToString; salvato come trasmesso.

<a name="uo-globalchatjoinchannel-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-globalchatjoinchannel-comportamento"></a>
### Comportamento

- Invia un Send_ChatJoinCommand con il nome del canale specificato. La presenza di un canale e il permesso di accesso sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-globalchatjoinchannel-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-globalchatjoinchannel-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede l'ingresso nel canale di chat globale.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Invia un Send_ChatJoinCommand con il nome del canale specificato. La presenza di un canale e il permesso di accesso sono determinati dal server. Il nome del canale attivo locale viene letto separatamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatjoinchannel-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatjoinchannel-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**Parametri:** `chName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](IT-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatleavechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatleavechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatleavechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatleavechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatleavechannel)

<a name="uo-globalchatleavechannel-firme-c"></a>
### Firme C#

```csharp
void UO.GlobalChatLeaveChannel();
```

Richieste di lasciare il canale di chat globale.

<a name="uo-globalchatleavechannel-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-globalchatleavechannel-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-globalchatleavechannel-comportamento"></a>
### Comportamento

- GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-globalchatleavechannel-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-globalchatleavechannel-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richieste di lasciare il canale di chat globale.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- GlobalChatLeave invia Send_ChatLeaveChannelCommand. Il nome del canale locale cambierà dopo l'elaborazione dei dati della chat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="uo-globalchatleavechannel-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatleavechannel-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](IT-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[Українська](UO-Topic-speech-chat#uo-globalchatsendmsg) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatsendmsg) · [English](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Français](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Español](ES-UO-Topic-speech-chat#uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatsendmsg) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatsendmsg) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

<a name="uo-globalchatsendmsg-firme-c"></a>
### Firme C#

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

Invia un messaggio alla chat globale.

<a name="uo-globalchatsendmsg-parametri"></a>
### Parametri

- `msgText` - Testo fino a ToString; salvato come trasmesso.

<a name="uo-globalchatsendmsg-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-globalchatsendmsg-comportamento"></a>
### Comportamento

- Invia un Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-globalchatsendmsg-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-globalchatsendmsg-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Invia un messaggio alla chat globale.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Invia un Send_ChatMessageCommand con il testo trasmesso. Il canale utilizza lo stato chat client/server; la squadra non sceglie il canale stesso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatsendmsg-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatsendmsg-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**Parametri:** `msgText` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](IT-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-msg"></a>
## UO.Msg

[Українська](UO-Topic-speech-chat#uo-msg) · [Русский](RU-UO-Topic-speech-chat#uo-msg) · [English](EN-UO-Topic-speech-chat#uo-msg) · [Deutsch](DE-UO-Topic-speech-chat#uo-msg) · [Français](FR-UO-Topic-speech-chat#uo-msg) · [Italiano](IT-UO-Topic-speech-chat#uo-msg) · [Español](ES-UO-Topic-speech-chat#uo-msg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-msg) · [日本語](JA-UO-Topic-speech-chat#uo-msg) · [한국어](KO-UO-Topic-speech-chat#uo-msg)

<a name="uo-msg-firme-c"></a>
### Firme C#

```csharp
void UO.Msg(object? message);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-msg-parametri"></a>
### Parametri

<a name="uo-msg-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-msg-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.
- Nonostante la parola Server nel nome o la somiglianza con un messaggio di rete, il comando stampa solo testo locale. Per parlare al mondo, usa UO.Say.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-msg-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-msg-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.Msg("Hello from C#");
```

<a name="uo-msg-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-msg-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-msg-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-msg-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Parametri:** `message` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](IT-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](IT-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-salute"></a>
## UO.Salute

[Українська](UO-Topic-speech-chat#uo-salute) · [Русский](RU-UO-Topic-speech-chat#uo-salute) · [English](EN-UO-Topic-speech-chat#uo-salute) · [Deutsch](DE-UO-Topic-speech-chat#uo-salute) · [Français](FR-UO-Topic-speech-chat#uo-salute) · [Italiano](IT-UO-Topic-speech-chat#uo-salute) · [Español](ES-UO-Topic-speech-chat#uo-salute) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-salute) · [日本語](JA-UO-Topic-speech-chat#uo-salute) · [한국어](KO-UO-Topic-speech-chat#uo-salute)

<a name="uo-salute-firme-c"></a>
### Firme C#

```csharp
void UO.Salute();
```

Richiede un'animazione di saluto.

<a name="uo-salute-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-salute-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-salute-comportamento"></a>
### Comportamento

- Salute chiama GameActions.EmoteAction("saluto") tramite Invoke. Questa è un'azione del personaggio, non il testo UO.Say.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-salute-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-salute-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="uo-salute-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede un'animazione di saluto.

```csharp
UO.Salute();
```

<a name="uo-salute-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Salute chiama GameActions.EmoteAction("saluto") tramite Invoke. Questa è un'azione del personaggio, non il testo UO.Say.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Salute();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-salute-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Salute();
        UO.Wait(1000);
        UO.Print("Salute requested");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-salute-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-salute-uosalute--uosalute"></a>
#### `UO.Salute()` — `UO.Salute()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b3399a6a704b1b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](IT-Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-say"></a>
## UO.Say

[Українська](UO-Topic-speech-chat#uo-say) · [Русский](RU-UO-Topic-speech-chat#uo-say) · [English](EN-UO-Topic-speech-chat#uo-say) · [Deutsch](DE-UO-Topic-speech-chat#uo-say) · [Français](FR-UO-Topic-speech-chat#uo-say) · [Italiano](IT-UO-Topic-speech-chat#uo-say) · [Español](ES-UO-Topic-speech-chat#uo-say) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-say) · [日本語](JA-UO-Topic-speech-chat#uo-say) · [한국어](KO-UO-Topic-speech-chat#uo-say)

<a name="uo-say-firme-c"></a>
### Firme C#

```csharp
void UO.Say(object? message);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

<a name="uo-say-parametri"></a>
### Parametri

<a name="uo-say-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-say-comportamento"></a>
### Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-say-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-say-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="uo-say-1-contatta-un-banchiere---sceneggiatura-diretta"></a>
#### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-2-comando-ad-un-animale-domestico-selezionato-per-nome---funzione-script"></a>
#### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.Say(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-3-chiedi-alla-banca-solo-quando-sovraccarico---classe-script"></a>
#### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.Say("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-say-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-say-uosaymessage--uosaystring"></a>
#### `UO.Say(message)` — `UO.Say(String)`

**Parametri:** `message` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](IT-Runtime-Helpers-7#helper-768e8e197d391cd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](IT-Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sayu"></a>
## UO.SayU

[Українська](UO-Topic-speech-chat#uo-sayu) · [Русский](RU-UO-Topic-speech-chat#uo-sayu) · [English](EN-UO-Topic-speech-chat#uo-sayu) · [Deutsch](DE-UO-Topic-speech-chat#uo-sayu) · [Français](FR-UO-Topic-speech-chat#uo-sayu) · [Italiano](IT-UO-Topic-speech-chat#uo-sayu) · [Español](ES-UO-Topic-speech-chat#uo-sayu) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-sayu) · [日本語](JA-UO-Topic-speech-chat#uo-sayu) · [한국어](KO-UO-Topic-speech-chat#uo-sayu)

<a name="uo-sayu-firme-c"></a>
### Firme C#

```csharp
void UO.SayU(object? text);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

<a name="uo-sayu-parametri"></a>
### Parametri

<a name="uo-sayu-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-sayu-comportamento"></a>
### Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-sayu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-sayu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SayU");
UO.SayU("bank");
```

<a name="uo-sayu-1-contatta-un-banchiere---sceneggiatura-diretta"></a>
#### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.SayU("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-2-comando-ad-un-animale-domestico-selezionato-per-nome---funzione-script"></a>
#### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.SayU(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-3-chiedi-alla-banca-solo-quando-sovraccarico---classe-script"></a>
#### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.SayU("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sayu-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-sayu-uosayutext--uosayuany"></a>
#### `UO.SayU(text)` — `UO.SayU(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-4#helper-42b888ecdbe82df7).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](IT-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uoamessage"></a>
## UO.UOAMessage

[Українська](UO-Topic-speech-chat#uo-uoamessage) · [Русский](RU-UO-Topic-speech-chat#uo-uoamessage) · [English](EN-UO-Topic-speech-chat#uo-uoamessage) · [Deutsch](DE-UO-Topic-speech-chat#uo-uoamessage) · [Français](FR-UO-Topic-speech-chat#uo-uoamessage) · [Italiano](IT-UO-Topic-speech-chat#uo-uoamessage) · [Español](ES-UO-Topic-speech-chat#uo-uoamessage) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uoamessage) · [日本語](JA-UO-Topic-speech-chat#uo-uoamessage) · [한국어](KO-UO-Topic-speech-chat#uo-uoamessage)

<a name="uo-uoamessage-firme-c"></a>
### Firme C#

```csharp
void UO.UOAMessage(object? text);
```

Stampa un messaggio locale su ClassicUO con hue impostato su UO.FontColor. Adatto per notifiche di script sull'inventario, sullo stato del percorso o sul completamento della fase.

<a name="uo-uoamessage-parametri"></a>
### Parametri

<a name="uo-uoamessage-valore-restituito"></a>
### Valore restituito

void: non restituisce testo, indice di registro o true/false. La chiamata esegue l'output locale; Non viene restituita alcuna conferma sul display.

<a name="uo-uoamessage-comportamento"></a>
### Comportamento

- Utilizza lo stato.FontColor del runtime corrente, originariamente 0x03B2. La registrazione passa attraverso l'area messaggi inferiore e il registro del client, nonché l'uscita IDE.
- Non invia la parola al server, non provoca una finestra pop-up, non invia un messaggio ad un altro giocatore. Il normale UO.Print ha il suo colore.
- Per il colore di un messaggio senza cambiare stato.FontColor puoi usare UO.Print(text,color).

<a name="uo-uoamessage-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-uoamessage-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="uo-uoamessage-1-evidenzia-avviso-inventario---script-diretto"></a>
#### 1. Evidenzia Avviso inventario - Script diretto

**Parametri e flusso di esecuzione:**

- 0x0021 — indice hue; La tonalità finale dipende dai file tonalità del cliente. Il messaggio è visibile localmente; non è parlato dal personaggio.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uoamessage-2-procedura-generale-di-notifica-del-colore---funzione-script"></a>
#### 2. Procedura generale di notifica del colore - Funzione script

**Parametri e flusso di esecuzione:**

- L'avviso completo accetta testo e hue. L'ultimo hue installato rimane per il successivo UOAMessage di questo runtime. Non esiste FontColor() integrato per la lettura qui.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-uoamessage-3-ripristina-colore-base-noto---classe-script"></a>
#### 3. Ripristina colore base noto - Classe script

**Parametri e flusso di esecuzione:**

- 0x03B2 — valore iniziale FontColor del nuovo runtime. Infine restituisce esattamente la base selezionata in caso di normale completamento/gestione degli errori; non ripristina il valore precedente sconosciuto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uoamessage-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](IT-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosay"></a>
## UO.UOSay

[Українська](UO-Topic-speech-chat#uo-uosay) · [Русский](RU-UO-Topic-speech-chat#uo-uosay) · [English](EN-UO-Topic-speech-chat#uo-uosay) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosay) · [Français](FR-UO-Topic-speech-chat#uo-uosay) · [Italiano](IT-UO-Topic-speech-chat#uo-uosay) · [Español](ES-UO-Topic-speech-chat#uo-uosay) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosay) · [日本語](JA-UO-Topic-speech-chat#uo-uosay) · [한국어](KO-UO-Topic-speech-chat#uo-uosay)

<a name="uo-uosay-firme-c"></a>
### Firme C#

```csharp
void UO.UOSay(object? text);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

<a name="uo-uosay-parametri"></a>
### Parametri

<a name="uo-uosay-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-uosay-comportamento"></a>
### Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosay-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-uosay-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="uo-uosay-1-contatta-un-banchiere---sceneggiatura-diretta"></a>
#### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-2-comando-ad-un-animale-domestico-selezionato-per-nome---funzione-script"></a>
#### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-3-chiedi-alla-banca-solo-quando-sovraccarico---classe-script"></a>
#### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosay-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](IT-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosaycolor"></a>
## UO.UOSayColor

[Українська](UO-Topic-speech-chat#uo-uosaycolor) · [Русский](RU-UO-Topic-speech-chat#uo-uosaycolor) · [English](EN-UO-Topic-speech-chat#uo-uosaycolor) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosaycolor) · [Français](FR-UO-Topic-speech-chat#uo-uosaycolor) · [Italiano](IT-UO-Topic-speech-chat#uo-uosaycolor) · [Español](ES-UO-Topic-speech-chat#uo-uosaycolor) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosaycolor) · [日本語](JA-UO-Topic-speech-chat#uo-uosaycolor) · [한국어](KO-UO-Topic-speech-chat#uo-uosaycolor)

<a name="uo-uosaycolor-firme-c"></a>
### Firme C#

```csharp
void UO.UOSayColor(object? text, object? color);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

<a name="uo-uosaycolor-parametri"></a>
### Parametri

- `color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato. Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore evidente, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.

<a name="uo-uosaycolor-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-uosaycolor-comportamento"></a>
### Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosaycolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-uosaycolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="uo-uosaycolor-1-contatta-un-banchiere---sceneggiatura-diretta"></a>
#### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-2-comando-ad-un-animale-domestico-selezionato-per-nome---funzione-script"></a>
#### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-3-chiedi-alla-banca-solo-quando-sovraccarico---classe-script"></a>
#### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosaycolor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**Parametri:** `text` (Any), `color` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](IT-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
