[Українська](UO-Topic-menus-context-menus) · [Русский](RU-UO-Topic-menus-context-menus) · [English](EN-UO-Topic-menus-context-menus) · [Deutsch](DE-UO-Topic-menus-context-menus) · [Français](FR-UO-Topic-menus-context-menus) · [Italiano](IT-UO-Topic-menus-context-menus) · [Español](ES-UO-Topic-menus-context-menus) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus) · [日本語](JA-UO-Topic-menus-context-menus) · [한국어](KO-UO-Topic-menus-context-menus)

# Menu e menu contestuali

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Vecchi menu, menu contestuali e immissione di testo. Questi sono meccanismi separati; prendere il numero della voce dalla risposta del menù desiderato.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| AutoMenu | [UO.AutoMenu](IT-UO-Topic-menus-context-menus#uo-automenu) |
| WaitMenu | [UO.WaitMenu](IT-UO-Topic-menus-context-menus#uo-waitmenu) |
| Menu Hooks | [UO.MenuHookPresent](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.CancelAllMenuHooks](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) |
| Voci di menu | [UO.GetMenuItems](IT-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) |
| CancelMenu | [UO.CancelMenu](IT-UO-Topic-menus-context-menus#uo-cancelmenu) |
| Context Menu | [UO.GetContextMenu](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.ClearContextMenu](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu) |
| RequestContextMenu | [UO.RequestContextMenu](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) |
| Context Menu Hooks | [UO.SetContextMenuHook](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Menù

[UO.AutoMenu](IT-UO-Topic-menus-context-menus#uo-automenu) · [UO.WaitMenu](IT-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.GetMenuItems](IT-UO-Topic-menus-context-menus#uo-getmenuitems) · [UO.GetMenuItemsEx](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [UO.GetLastMenuItems](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [UO.MenuHookPresent](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) · [UO.MenuPresent](IT-UO-Topic-menus-context-menus#uo-menupresent) · [UO.CancelAllMenuHooks](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [UO.CancelMenu](IT-UO-Topic-menus-context-menus#uo-cancelmenu) · [UO.CloseMenu](IT-UO-Topic-menus-context-menus#uo-closemenu) · [UO.WaitingForMenu](IT-UO-Topic-menus-context-menus#uo-waitingformenu) · [UO.WaitingMenu](IT-UO-Topic-menus-context-menus#uo-waitingmenu)

### Menù contestuale

[UO.GetContextMenu](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) · [UO.RequestContextMenu](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [UO.SetContextMenuHook](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [UO.ClearContextMenu](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu)

### Inserimento di testo

[UO.WaitTextEntry](IT-UO-Topic-menus-context-menus#uo-waittextentry) · [UO.ConsoleEntryReply](IT-UO-Topic-menus-context-menus#uo-consoleentryreply) · [UO.ConsoleEntryUnicodeReply](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.RequestContextMenu

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu)

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitMenu

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-menus-context-menus#uo-waitmenu)

```csharp
UO.WaitMenu("Craft", "Tools");
```

## Riferimento completo dei comandi

---

<a name="uo-automenu"></a>
## UO.AutoMenu

[Українська](UO-Topic-menus-context-menus#uo-automenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-automenu) · [English](EN-UO-Topic-menus-context-menus#uo-automenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-automenu) · [Français](FR-UO-Topic-menus-context-menus#uo-automenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-automenu) · [Español](ES-UO-Topic-menus-context-menus#uo-automenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-automenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-automenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-automenu)

<a name="uo-automenu-firme-c"></a>
### Firme C#

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registra un hook di menu persistente: quando viene visualizzato un menu del server con una didascalia adatta, il client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo sincrono.

<a name="uo-automenu-parametri"></a>
### Parametri

- `prompt` — sottostringa del titolo del menu del server.
- `choice` — sottostringa della firma della voce di menu.

<a name="uo-automenu-valore-restituito"></a>
### Valore restituito

`void`. La chiamata registra solo un hook e non segnala se il menu è stato trovato o se la voce è stata selezionata con successo.

<a name="uo-automenu-comportamento"></a>
### Comportamento

- Ogni volta che il client viene aggiornato, l'hook cerca un menu del server che non è stato ancora chiuso e il cui titolo contiene `prompt`. Se viene trovato un elemento la cui firma contiene `choice`, il client lo seleziona. L'hook rimane registrato dopo la selezione, quindi funzionerà sui successivi menu di abbinamento. Puoi rimuovere i ganci usando `UO.CancelMenu()`.

<a name="uo-automenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-automenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-1-attendi-un-menu-dal-titolo-scegli-materiale-e-seleziona-la-voce-con-il-testo-rame---sceneggiatura-diretta"></a>
#### 1. Attendi un menu dal titolo "Scegli materiale" e seleziona la voce con il testo "Rame". - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Attendi un menu dal titolo "Scegli materiale" e seleziona la voce con il testo "Rame".

```csharp
UO.AutoMenu("Choose material", "Copper");
```

<a name="uo-automenu-2-le-sottostringhe-vengono-confrontate-senza-distinzione-tra-maiuscole-e-minuscole-laggancio-influisce-anche-sui-successivi-menu-abbinati---funzione-di-script"></a>
#### 2. Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; l'aggancio influisce anche sui successivi menu abbinati. - funzione di script

**Parametri e flusso di esecuzione:**

- Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; l'aggancio influisce anche sui successivi menu abbinati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

<a name="uo-automenu-3-registra-un-hook-per-la-durata-di-questa-attività-quindi-elimina-tutti-gli-hook-per-questo-client---lezione-di-sceneggiatura"></a>
#### 3. Registra un hook per la durata di questa attività, quindi elimina tutti gli hook per questo client. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Registra un hook per la durata di questa attività, quindi elimina tutti gli hook per questo client.
- È possibile eseguire altre azioni di script prima che venga visualizzato il menu.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```

---

<a name="uo-cancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[Українська](UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [English](EN-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelallmenuhooks) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

<a name="uo-cancelallmenuhooks-firme-c"></a>
### Firme C#

```csharp
void UO.CancelAllMenuHooks();
```

Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.

<a name="uo-cancelallmenuhooks-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-cancelallmenuhooks-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-cancelallmenuhooks-comportamento"></a>
### Comportamento

- Chiama il direttore ClearMenuHooks. Le regole di selezione singole e persistenti vengono rimosse, incluse AutoMenu e WaitMenu. Questo comando non chiude i menu già aperti; CloseMenu viene utilizzato per questo.

<a name="uo-cancelallmenuhooks-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-cancelallmenuhooks-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-1-rimuovi-tutti-gli-hook-script-diretto"></a>
#### 1. Rimuovi tutti gli hook: script diretto

**Parametri e flusso di esecuzione:**

- La rimozione si applica all'intero set di hook del menu client.

```csharp
UO.CancelAllMenuHooks();
```

<a name="uo-cancelallmenuhooks-2-limita-lazione-automenu---funzione-script"></a>
#### 2. Limita l'azione AutoMenu - funzione script

**Parametri e flusso di esecuzione:**

- Il gancio viene immediatamente rimosso; i menu abbinati futuri non verranno più selezionati automaticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="uo-cancelallmenuhooks-3-interrompi-la-selezione-automatica-e-chiudi-il-menu---classe-di-script"></a>
#### 3. Interrompi la selezione automatica e chiudi il menu - classe di script

**Parametri e flusso di esecuzione:**

- Il primo comando rimuove gli hook; il secondo cancella separatamente i vecchi menù aperti.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

---

<a name="uo-cancelmenu"></a>
## UO.CancelMenu

[Українська](UO-Topic-menus-context-menus#uo-cancelmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-cancelmenu) · [English](EN-UO-Topic-menus-context-menus#uo-cancelmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-cancelmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-cancelmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-cancelmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-cancelmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-cancelmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-cancelmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-cancelmenu)

<a name="uo-cancelmenu-firme-c"></a>
### Firme C#

```csharp
void UO.CancelMenu();
```

Rimuove tutti gli hook automatici registrati dai vecchi menu del server client.

<a name="uo-cancelmenu-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-cancelmenu-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-cancelmenu-comportamento"></a>
### Comportamento

- Chiama il direttore ClearMenuHooks. Le regole di selezione singole e persistenti vengono rimosse, incluse AutoMenu e WaitMenu. Questo comando non chiude i menu già aperti; CloseMenu viene utilizzato per questo.

<a name="uo-cancelmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-cancelmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CancelMenu");
UO.CancelMenu();
```

<a name="uo-cancelmenu-1-rimuovi-tutti-gli-hook-script-diretto"></a>
#### 1. Rimuovi tutti gli hook: script diretto

**Parametri e flusso di esecuzione:**

- La rimozione si applica all'intero set di hook del menu client.

```csharp
UO.CancelMenu();
```

<a name="uo-cancelmenu-2-limita-lazione-automenu---funzione-script"></a>
#### 2. Limita l'azione AutoMenu - funzione script

**Parametri e flusso di esecuzione:**

- Il gancio viene immediatamente rimosso; i menu abbinati futuri non verranno più selezionati automaticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelMenu();
    return null;
}
```

<a name="uo-cancelmenu-3-interrompi-la-selezione-automatica-e-chiudi-il-menu---classe-di-script"></a>
#### 3. Interrompi la selezione automatica e chiudi il menu - classe di script

**Parametri e flusso di esecuzione:**

- Il primo comando rimuove gli hook; il secondo cancella separatamente i vecchi menù aperti.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.CancelMenu();
        UO.CloseMenu();
        return null;
    }
}
```

---

<a name="uo-clearcontextmenu"></a>
## UO.ClearContextMenu

[Українська](UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-clearcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-clearcontextmenu)

<a name="uo-clearcontextmenu-firme-c"></a>
### Firme C#

```csharp
void UO.ClearContextMenu();
```

Rimuove il modello di menu contestuale locale corrente.

<a name="uo-clearcontextmenu-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-clearcontextmenu-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-clearcontextmenu-comportamento"></a>
### Comportamento

- Chiama Dispose su ServerMenus.Context se esiste un modello; dopo la richiesta successiva potrebbe apparire un nuovo menu del server. Questo non è CloseMenu.

<a name="uo-clearcontextmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clearcontextmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ClearContextMenu");
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-1-stato-chiaro-sceneggiatura-diretta"></a>
#### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Rimuove il modello di menu contestuale locale corrente.

```csharp
UO.ClearContextMenu();
```

<a name="uo-clearcontextmenu-2-cancella-dopo-linstallazione---funzione-script"></a>
#### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Rimuovi il menu contestuale locale dopo aver letto l'istantanea.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
    return null;
}
```

<a name="uo-clearcontextmenu-3-rieliminazione-classe-di-script"></a>
#### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```

---

<a name="uo-closemenu"></a>
## UO.CloseMenu

[Українська](UO-Topic-menus-context-menus#uo-closemenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-closemenu) · [English](EN-UO-Topic-menus-context-menus#uo-closemenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-closemenu) · [Français](FR-UO-Topic-menus-context-menus#uo-closemenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-closemenu) · [Español](ES-UO-Topic-menus-context-menus#uo-closemenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-closemenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-closemenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-closemenu)

<a name="uo-closemenu-firme-c"></a>
### Firme C#

```csharp
void UO.CloseMenu();
```

Cancella tutti i menu del vecchio server attivi tramite CancelForYoko.

<a name="uo-closemenu-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-closemenu-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-closemenu-comportamento"></a>
### Comportamento

- Scorre lo snapshot ServerMenus ed elimina ogni modello. Non rimuove gli hook automatici dei menu e non chiude finestre gump/interfaccia arbitrarie.

<a name="uo-closemenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-closemenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="uo-closemenu-1-annulla-i-menu-aperti---script-diretto"></a>
#### 1. Annulla i menu aperti - script diretto

**Parametri e flusso di esecuzione:**

- La cancellazione si applica ai vecchi menu MenuGump/server.

```csharp
UO.CloseMenu();
```

<a name="uo-closemenu-2-rimuovi-i-ganci-e-annulla-il-menu---funzione-script"></a>
#### 2. Rimuovi i ganci e annulla il menu - funzione script

**Parametri e flusso di esecuzione:**

- La selezione automatica e i menu aperti sono gestiti da comandi separati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="uo-closemenu-3-annulla-dopo-la-visualizzazione---classe-di-script"></a>
#### 3. Annulla dopo la visualizzazione - Classe di script

**Parametri e flusso di esecuzione:**

- Un'istantanea dell'elenco viene salvata negli elementi anche dopo aver annullato il menu.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-consoleentryreply"></a>
## UO.ConsoleEntryReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryreply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryreply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryreply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryreply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryreply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryreply)

<a name="uo-consoleentryreply-firme-c"></a>
### Firme C#

```csharp
void UO.ConsoleEntryReply(object? arg0);
```

Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryreply-parametri"></a>
### Parametri

- `Text` — Il valore da convertire in una stringa. Una stringa vuota viene inviata come risposta vuota.

<a name="uo-consoleentryreply-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-consoleentryreply-comportamento"></a>
### Comportamento

- Entrambe le squadre si dirigono a ReplyServerPrompt. Il tipo di pacchetto ASCII/Unicode viene selezionato in base allo stato del prompt del server salvato; Il nome del comando non impone una codifica separata. Se non è presente alcuna richiesta attiva, il manager non invia una risposta.

<a name="uo-consoleentryreply-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-consoleentryreply-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-1-risposta-al-prompt-script-diretto"></a>
#### 1. Risposta al prompt: script diretto

**Parametri e flusso di esecuzione:**

- L'invio si riferisce alla richiesta di input del server corrente.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="uo-consoleentryreply-2-risposta-vuota-funzione-dello-script"></a>
#### 2. Risposta vuota: funzione dello script

**Parametri e flusso di esecuzione:**

- Il testo vuoto viene inviato al manager come risposta vuota.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="uo-consoleentryreply-3-risposta-dalla-variabile---classe-script"></a>
#### 3. Risposta dalla variabile - classe script

**Parametri e flusso di esecuzione:**

- Il nome della variabile non influisce sul formato del prompt del server selezionato.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

---

<a name="uo-consoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Українська](UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Русский](RU-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [English](EN-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Français](FR-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Italiano](IT-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [Español](ES-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [日本語](JA-UO-Topic-menus-context-menus#uo-consoleentryunicodereply) · [한국어](KO-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

<a name="uo-consoleentryunicodereply-firme-c"></a>
### Firme C#

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Risponde con testo al prompt del server attivo tramite MessageManager.SendServerPromptResponse.

<a name="uo-consoleentryunicodereply-parametri"></a>
### Parametri

- `Text` — Il valore da convertire in una stringa. Una stringa vuota viene inviata come risposta vuota.

<a name="uo-consoleentryunicodereply-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-consoleentryunicodereply-comportamento"></a>
### Comportamento

- Entrambe le squadre si dirigono a ReplyServerPrompt. Il tipo di pacchetto ASCII/Unicode viene selezionato in base allo stato del prompt del server salvato; Il nome del comando non impone una codifica separata. Se non è presente alcuna richiesta attiva, il manager non invia una risposta.

<a name="uo-consoleentryunicodereply-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-consoleentryunicodereply-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-1-risposta-al-prompt-script-diretto"></a>
#### 1. Risposta al prompt: script diretto

**Parametri e flusso di esecuzione:**

- L'invio si riferisce alla richiesta di input del server corrente.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="uo-consoleentryunicodereply-2-risposta-vuota-funzione-dello-script"></a>
#### 2. Risposta vuota: funzione dello script

**Parametri e flusso di esecuzione:**

- Il testo vuoto viene inviato al manager come risposta vuota.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="uo-consoleentryunicodereply-3-risposta-dalla-variabile---classe-script"></a>
#### 3. Risposta dalla variabile - classe script

**Parametri e flusso di esecuzione:**

- Il nome della variabile non influisce sul formato del prompt del server selezionato.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

---

<a name="uo-getcontextmenu"></a>
## UO.GetContextMenu

[Українська](UO-Topic-menus-context-menus#uo-getcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-getcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-getcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-getcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-getcontextmenu)

<a name="uo-getcontextmenu-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetContextMenu();
```

Legge le stringhe di elementi del modello di menu contestuale corrente.

<a name="uo-getcontextmenu-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getcontextmenu-valore-restituito"></a>
### Valore restituito

Array di stringhe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array vuoto.

<a name="uo-getcontextmenu-comportamento"></a>
### Comportamento

- Non invia RequestContextMenu e non attende una risposta dal server. Per ottenere un nuovo menu, richiederlo prima separatamente e attendere la visualizzazione del modello. ClearContextMenu cancella il modello dopo la lettura.

<a name="uo-getcontextmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getcontextmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcontextmenu-1-leggi-il-menu-corrente---script-diretto"></a>
#### 1. Leggi il menu corrente - script diretto

**Parametri e flusso di esecuzione:**

- Viene letto il modello esistente.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcontextmenu-2-richiedi-e-leggi-più-tardi---funzione-script"></a>
#### 2. Richiedi e leggi più tardi - Funzione script

**Parametri e flusso di esecuzione:**

- 500 ms - esempio di pausa, non garanzia di risposta del server; un array vuoto è accettabile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-getcontextmenu-3-istantanea-prima-della-pulizia-classe-di-script"></a>
#### 3. Istantanea prima della pulizia: classe di script

**Parametri e flusso di esecuzione:**

- L'array salvato non scompare dopo aver cancellato il modello di menu.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getlastmenuitems"></a>
## UO.GetLastMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getlastmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getlastmenuitems)

<a name="uo-getlastmenuitems-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetLastMenuItems();
```

Legge le voci del menu del vecchio server già aperto.

<a name="uo-getlastmenuitems-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getlastmenuitems-valore-restituito"></a>
### Valore restituito

Matrice di stringhe. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto risulta in un array vuoto.

<a name="uo-getlastmenuitems-comportamento"></a>
### Comportamento

- È selezionato l'ultimo menu foto ServerMenus. Il comando non apre il menu, non inserisce un hook e non seleziona un elemento. Questo non è un menu contestuale o un normale gump del server.
- L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

<a name="uo-getlastmenuitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getlastmenuitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetLastMenuItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlastmenuitems-1-visualizza-tutti-gli-elementi---script-diretto"></a>
#### 1. Visualizza tutti gli elementi - script diretto

**Parametri e flusso di esecuzione:**

- Un array vuoto è sicuro per il ciclo.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlastmenuitems-2-il-primo-punto-è-la-funzione-dello-script"></a>
#### 2. Il primo punto è la funzione dello script

**Parametri e flusso di esecuzione:**

- L'indice 0 viene letto solo dopo aver controllato la dimensione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlastmenuitems-3-salva-istantanea-prima-di-chiudere---classe-di-script"></a>
#### 3. Salva istantanea prima di chiudere - Classe di script

**Parametri e flusso di esecuzione:**

- L'array rimane disponibile dopo aver annullato il menu del server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getmenuitems"></a>
## UO.GetMenuItems

[Українська](UO-Topic-menus-context-menus#uo-getmenuitems) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitems) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitems) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitems) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitems) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitems) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitems) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitems) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitems) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitems)

<a name="uo-getmenuitems-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetMenuItems(object? arg0);
```

Legge le voci del menu del vecchio server già aperto.

<a name="uo-getmenuitems-parametri"></a>
### Parametri

- `Caption` — Sottostringa del titolo del vecchio menu del server; cerca OrdinalIgnoreCase. Una riga vuota corrisponde a qualsiasi intestazione.

<a name="uo-getmenuitems-valore-restituito"></a>
### Valore restituito

Matrice di stringhe. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto risulta in un array vuoto.

<a name="uo-getmenuitems-comportamento"></a>
### Comportamento

- Viene selezionato l'ultimo menu non eliminato con la sottostringa del titolo corrispondente. Il comando non apre il menu, non inserisce un hook e non seleziona un elemento. Questo non è un menu contestuale o un normale gump del server.
- L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

<a name="uo-getmenuitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getmenuitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetMenuItems("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitems-1-visualizza-tutti-gli-elementi---script-diretto"></a>
#### 1. Visualizza tutti gli elementi - script diretto

**Parametri e flusso di esecuzione:**

- Un array vuoto è sicuro per il ciclo.

```csharp
var items = UO.GetMenuItems("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitems-2-il-primo-punto-è-la-funzione-dello-script"></a>
#### 2. Il primo punto è la funzione dello script

**Parametri e flusso di esecuzione:**

- L'indice 0 viene letto solo dopo aver controllato la dimensione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItems("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitems-3-salva-istantanea-prima-di-chiudere---classe-di-script"></a>
#### 3. Salva istantanea prima di chiudere - Classe di script

**Parametri e flusso di esecuzione:**

- L'array rimane disponibile dopo aver annullato il menu del server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetMenuItems("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getmenuitemsex"></a>
## UO.GetMenuItemsEx

[Українська](UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Русский](RU-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [English](EN-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Français](FR-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Italiano](IT-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [Español](ES-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [日本語](JA-UO-Topic-menus-context-menus#uo-getmenuitemsex) · [한국어](KO-UO-Topic-menus-context-menus#uo-getmenuitemsex)

<a name="uo-getmenuitemsex-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

Legge le voci del menu del vecchio server già aperto.

<a name="uo-getmenuitemsex-parametri"></a>
### Parametri

- `Caption` — Sottostringa del titolo del vecchio menu del server; cerca OrdinalIgnoreCase. Una riga vuota corrisponde a qualsiasi intestazione.

<a name="uo-getmenuitemsex-valore-restituito"></a>
### Valore restituito

Matrice di stringhe. Stringhe graphicHex|hueHex|indice|nome, ad esempio 0x0001|0x0000|1|scelta. La mancanza di un menu adatto risulta in un array vuoto.

<a name="uo-getmenuitemsex-comportamento"></a>
### Comportamento

- Viene selezionato l'ultimo menu non eliminato con la sottostringa del titolo corrispondente. Il comando non apre il menu, non inserisce un hook e non seleziona un elemento. Questo non è un menu contestuale o un normale gump del server.
- L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

<a name="uo-getmenuitemsex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getmenuitemsex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetMenuItemsEx("");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmenuitemsex-1-visualizza-tutti-gli-elementi---script-diretto"></a>
#### 1. Visualizza tutti gli elementi - script diretto

**Parametri e flusso di esecuzione:**

- Un array vuoto è sicuro per il ciclo.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmenuitemsex-2-il-primo-punto-è-la-funzione-dello-script"></a>
#### 2. Il primo punto è la funzione dello script

**Parametri e flusso di esecuzione:**

- L'indice 0 viene letto solo dopo aver controllato la dimensione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmenuitemsex-3-salva-istantanea-prima-di-chiudere---classe-di-script"></a>
#### 3. Salva istantanea prima di chiudere - Classe di script

**Parametri e flusso di esecuzione:**

- L'array rimane disponibile dopo aver annullato il menu del server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-menuhookpresent"></a>
## UO.MenuHookPresent

[Українська](UO-Topic-menus-context-menus#uo-menuhookpresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menuhookpresent) · [English](EN-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menuhookpresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menuhookpresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menuhookpresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menuhookpresent)

<a name="uo-menuhookpresent-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MenuHookPresent();
```

Legge la presenza di ganci di menu registrati.

<a name="uo-menuhookpresent-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-menuhookpresent-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - _manager.HasMenuHooks, 0 - nessun hook. Il menu stesso potrebbe ancora mancare.

<a name="uo-menuhookpresent-comportamento"></a>
### Comportamento

- Legge la presenza di ganci di menu registrati. Non attende un menu, non controlla il gump del server e non consuma un hook.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-menuhookpresent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-menuhookpresent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menuhookpresent-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge la presenza di ganci di menu registrati.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="uo-menuhookpresent-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Legge la presenza di ganci di menu registrati. Non attende un menu, non controlla il gump del server e non consuma un hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

<a name="uo-menuhookpresent-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-menupresent"></a>
## UO.MenuPresent

[Українська](UO-Topic-menus-context-menus#uo-menupresent) · [Русский](RU-UO-Topic-menus-context-menus#uo-menupresent) · [English](EN-UO-Topic-menus-context-menus#uo-menupresent) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-menupresent) · [Français](FR-UO-Topic-menus-context-menus#uo-menupresent) · [Italiano](IT-UO-Topic-menus-context-menus#uo-menupresent) · [Español](ES-UO-Topic-menus-context-menus#uo-menupresent) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-menupresent) · [日本語](JA-UO-Topic-menus-context-menus#uo-menupresent) · [한국어](KO-UO-Topic-menus-context-menus#uo-menupresent)

<a name="uo-menupresent-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MenuPresent();
```

MenuPresent chiama direttamente WaitingMenu.

<a name="uo-menupresent-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-menupresent-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - c'è un menu del server, 0 - no.

<a name="uo-menupresent-comportamento"></a>
### Comportamento

- MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hook registrati.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-menupresent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-menupresent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-menupresent-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- MenuPresent chiama direttamente WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="uo-menupresent-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hook registrati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-menupresent-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-requestcontextmenu"></a>
## UO.RequestContextMenu

[Українська](UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [English](EN-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-requestcontextmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-requestcontextmenu)

<a name="uo-requestcontextmenu-firme-c"></a>
### Firme C#

```csharp
void UO.RequestContextMenu(object? arg0);
```

Richiede il menu contestuale dell'oggetto.

<a name="uo-requestcontextmenu-parametri"></a>
### Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-requestcontextmenu-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-requestcontextmenu-comportamento"></a>
### Comportamento

- Chiamate del bridge GameActions.OpenPopupMenu. La risposta viene salvata separatamente e letta GetContextMenu; Il comando non seleziona la barra dei menu.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-requestcontextmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-requestcontextmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="uo-requestcontextmenu-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede il menu contestuale dell'oggetto.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Chiamate del bridge GameActions.OpenPopupMenu. La risposta viene salvata separatamente e letta GetContextMenu; Il comando non seleziona la barra dei menu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requestcontextmenu-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setcontextmenuhook"></a>
## UO.SetContextMenuHook

[Українська](UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Русский](RU-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [English](EN-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Français](FR-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Italiano](IT-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [Español](ES-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [日本語](JA-UO-Topic-menus-context-menus#uo-setcontextmenuhook) · [한국어](KO-UO-Topic-menus-context-menus#uo-setcontextmenuhook)

<a name="uo-setcontextmenuhook-firme-c"></a>
### Firme C#

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registra una selezione una tantum di una voce del menu contestuale.

<a name="uo-setcontextmenuhook-parametri"></a>
### Parametri

- `MenuID` — Seriale dell'oggetto menu, ridotto a uint; 0 si adatta a qualsiasi serial. Questo non è il server gump ID.
- `EntryNumber` — Indice del punto zero; un valore negativo disabilita l'hook di contesto in sospeso. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="uo-setcontextmenuhook-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setcontextmenuhook-comportamento"></a>
### Comportamento

- Bridge passa i dati a _manager.SetContextMenuHook, dove è archiviato _contextMenuSerial/_contextMenuEntry. Il gestore ProcessMenuHooks attende un menu contestuale corrispondente esistente.
- Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata in sé non blocca né conferma l'azione del server.

<a name="uo-setcontextmenuhook-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setcontextmenuhook-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Registra una selezione una tantum di una voce del menu contestuale.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="uo-setcontextmenuhook-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge passa i dati a _manager.SetContextMenuHook, dove è archiviato _contextMenuSerial/_contextMenuEntry. Il gestore ProcessMenuHooks attende un menu contestuale corrispondente esistente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="uo-setcontextmenuhook-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata in sé non blocca né conferma l'azione del server.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

---

<a name="uo-waitmenu"></a>
## UO.WaitMenu

[Українська](UO-Topic-menus-context-menus#uo-waitmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitmenu)

<a name="uo-waitmenu-firme-c"></a>
### Firme C#

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Registra fino a tre hook di menu utilizzabili una sola volta.

<a name="uo-waitmenu-parametri"></a>
### Parametri

- `prompt` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `MenuCaption` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt1` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt2` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt3` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `choice` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `ElementCaption` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `choice1` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `choice2` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `choice3` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.

<a name="uo-waitmenu-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-waitmenu-comportamento"></a>
### Comportamento

- Ogni coppia viene passata a _manager.AddMenuHook(prompt, scelta, false). Le forme registrate sono argomenti 2/4/6. false denota un hook occasionale; AutoMenu/due argomenti VendorMenu usa un hook costante.
- Non blocca lo script finché non viene visualizzato il menu. Il gancio viene consumato dal gestore quando il menu è adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per un menu utilizzare WaitingMenu, per i ganci - MenuHookPresent.
- Per i moduli di menu/scelta, il gestore seleziona il primo menu il cui titolo contiene prompt, senza distinzione tra maiuscole e minuscole; SessionMenu seleziona il primo elemento il cui nome contiene una scelta, anch'essa senza distinzione tra maiuscole e minuscole. Il testo vuoto è adatto a chiunque; il testo numerico è un frammento del nome, non un indice. Una selezione riuscita invia una risposta e chiude il menu locale. Un hook singolo viene eliminato solo dopo una selezione riuscita; rimane un gancio permanente.

<a name="uo-waitmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waitmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Registra fino a tre hook di menu utilizzabili una sola volta.

```csharp
UO.WaitMenu("Craft", "Tools");
```

<a name="uo-waitmenu-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Ogni coppia viene passata a _manager.AddMenuHook(prompt, scelta, false). Le forme registrate sono argomenti 2/4/6. false denota un hook occasionale; AutoMenu/due argomenti VendorMenu usa un hook costante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

<a name="uo-waitmenu-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non blocca lo script finché non viene visualizzato il menu. Il gancio viene consumato dal gestore quando il menu è adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per un menu utilizzare WaitingMenu, per i ganci - MenuHookPresent.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```

---

<a name="uo-waittextentry"></a>
## UO.WaitTextEntry

[Українська](UO-Topic-menus-context-menus#uo-waittextentry) · [Русский](RU-UO-Topic-menus-context-menus#uo-waittextentry) · [English](EN-UO-Topic-menus-context-menus#uo-waittextentry) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waittextentry) · [Français](FR-UO-Topic-menus-context-menus#uo-waittextentry) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waittextentry) · [Español](ES-UO-Topic-menus-context-menus#uo-waittextentry) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waittextentry) · [日本語](JA-UO-Topic-menus-context-menus#uo-waittextentry) · [한국어](KO-UO-Topic-menus-context-menus#uo-waittextentry)

<a name="uo-waittextentry-firme-c"></a>
### Firme C#

```csharp
void UO.WaitTextEntry(object? arg0);
```

Cerca di scrivere il testo nella voce di testo del gump corrente.

<a name="uo-waittextentry-parametri"></a>
### Parametri

- `Value` - Testo fino a ToString; salvato come trasmesso.

<a name="uo-waittextentry-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-waittextentry-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.
- Non aspetta un gump futuro, non apre un prompt e non registra un hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/index esplicito.

<a name="uo-waittextentry-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waittextentry-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.WaitTextEntry");
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cerca di scrivere il testo nella voce di testo del gump corrente.

```csharp
UO.WaitTextEntry("Example");
```

<a name="uo-waittextentry-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitTextEntry("Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittextentry-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non aspetta un gump futuro, non apre un prompt e non registra un hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/index esplicito.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.WaitTextEntry("Example");
        UO.Print("Check the target field in the current gump");
        return null;
    }
}
```

---

<a name="uo-waitingformenu"></a>
## UO.WaitingForMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingformenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingformenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingformenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingformenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingformenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingformenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingformenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingformenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingformenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingformenu)

<a name="uo-waitingformenu-firme-c"></a>
### Firme C#

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Il numero richiesto di apparizioni del menu del server è limitato.

<a name="uo-waitingformenu-parametri"></a>
### Parametri

- `delay` — timeout int in millisecondi, il negativo diventa 0. Anche con 0 viene eseguito un controllo.
- `delayValue` — timeout int in millisecondi, il negativo diventa 0. Anche con 0 viene eseguito un controllo.
- `menuCount` - Numero facoltativo di presenze, minimo 1; l'impostazione predefinita è 1. Questo non è il numero di voci di menu.
- `menuCountValue` - Numero facoltativo di presenze, minimo 1; l'impostazione predefinita è 1. Questo non è il numero di voci di menu.
- `blockMenu` — Un numero opzionale diverso da zero chiude il menu quando la condizione è soddisfatta; 0 lo lascia.
- `blockMenuValue` — Un numero opzionale diverso da zero chiude il menu quando la condizione è soddisfatta; 0 lo lascia.
- `menuName` - Titolo esatto opzionale, con distinzione tra maiuscole e minuscole; vuoto permette a chiunque.
- `menuNameValue` - Titolo esatto opzionale, con distinzione tra maiuscole e minuscole; vuoto permette a chiunque.
- `skillOrSerial` - Ultimo argomento facoltativo: TriggerWaitAction può utilizzare prima l'abilità denominata o l'oggetto denominato serial. Per impostazione predefinita, 0 non è alcuna azione.

<a name="uo-waitingformenu-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - si notano almeno menuCount diverse occorrenze e l'ultima ha il titolo desiderato; 0 - timeout. Il menu esistente può essere contato immediatamente.

<a name="uo-waitingformenu-comportamento"></a>
### Comportamento

- Dopo TriggerWaitAction si legge GetLastMenuIdentity; la nuova identità aumenta il contatore. Un'identità vuota resetta la memoria di quella precedente, quindi lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.
- Il limite del conteggio viene controllato solo con una nuova identità. Se e corrisponde, blockMenu chiude il menu. Tra i controlli da UO.Wait a 25 ms; l'intestazione viene controllata da Ordinal, non da sottostringa.

<a name="uo-waitingformenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waitingformenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

<a name="uo-waitingformenu-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il numero richiesto di apparizioni del menu del server è limitato.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

<a name="uo-waitingformenu-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Dopo TriggerWaitAction si legge GetLastMenuIdentity; la nuova identità aumenta il contatore. Un'identità vuota resetta la memoria di quella precedente, quindi lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

<a name="uo-waitingformenu-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il limite del conteggio viene controllato solo con una nuova identità. Se e corrisponde, blockMenu chiude il menu. Tra i controlli da UO.Wait a 25 ms; l'intestazione viene controllata da Ordinal, non da sottostringa.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitingmenu"></a>
## UO.WaitingMenu

[Українська](UO-Topic-menus-context-menus#uo-waitingmenu) · [Русский](RU-UO-Topic-menus-context-menus#uo-waitingmenu) · [English](EN-UO-Topic-menus-context-menus#uo-waitingmenu) · [Deutsch](DE-UO-Topic-menus-context-menus#uo-waitingmenu) · [Français](FR-UO-Topic-menus-context-menus#uo-waitingmenu) · [Italiano](IT-UO-Topic-menus-context-menus#uo-waitingmenu) · [Español](ES-UO-Topic-menus-context-menus#uo-waitingmenu) · [繁體中文](ZH-TW-UO-Topic-menus-context-menus#uo-waitingmenu) · [日本語](JA-UO-Topic-menus-context-menus#uo-waitingmenu) · [한국어](KO-UO-Topic-menus-context-menus#uo-waitingmenu)

<a name="uo-waitingmenu-firme-c"></a>
### Firme C#

```csharp
int UO.WaitingMenu();
```

Legge _world.ServerMenus.Snapshot().Length != 0.

<a name="uo-waitingmenu-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-waitingmenu-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - ServerMenus ha almeno un menu, 0 - no. Questo significa avere un menu, non aspettare uno script.

<a name="uo-waitingmenu-comportamento"></a>
### Comportamento

- Legge _world.ServerMenus.Snapshot().Length != 0. I menu dei server legacy sono separati dai normali menu del server e dai menu contestuali.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-waitingmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-waitingmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.WaitingMenu();
UO.Print("WaitingMenu: " + Convert.ToString(result));
```

<a name="uo-waitingmenu-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

<a name="uo-waitingmenu-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Legge _world.ServerMenus.Snapshot().Length != 0. I menu dei server legacy sono separati dai normali menu del server e dai menu contestuali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitingmenu-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
