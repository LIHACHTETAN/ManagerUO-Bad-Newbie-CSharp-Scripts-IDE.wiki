[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Cliente e connessione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Connessione, stato di accesso al mondo, latenza, indirizzo del server ed elenco dei caratteri.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Connect | [UO.Connect](IT-UO-Topic-client-connection#uo-connect) |
| Disconnect | [UO.Disconnect](IT-UO-Topic-client-connection#uo-disconnect) |
| Connected | [UO.Connected](IT-UO-Topic-client-connection#uo-connected) |
| Online | [UO.Online](IT-UO-Topic-client-connection#uo-online) |
| Ping | [UO.GetPing](IT-UO-Topic-client-connection#uo-getping) |
| Server IP | [UO.GameServerIPString](IT-UO-Topic-client-connection#uo-gameserveripstring) |
| Shard Name | [UO.ShardName](IT-UO-Topic-client-connection#uo-shardname) |
| Shard Path | [UO.ShardPath](IT-UO-Topic-client-connection#uo-shardpath) |
| Elenco caratteri | [UO.GetCharsListForShard](IT-UO-Topic-client-connection#uo-getcharslistforshard) |
| Resend | [UO.Resend](IT-UO-Topic-client-connection#uo-resend) |
| CheckLag | [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Connessione

[UO.Connect](IT-UO-Topic-client-connection#uo-connect) · [UO.Disconnect](IT-UO-Topic-client-connection#uo-disconnect) · [UO.Connected](IT-UO-Topic-client-connection#uo-connected) · [UO.Online](IT-UO-Topic-client-connection#uo-online) · [UO.IsOnline](IT-UO-Topic-client-connection#uo-isonline) · [UO.ConnectedTime](IT-UO-Topic-client-connection#uo-connectedtime) · [UO.DisconnectedTime](IT-UO-Topic-client-connection#uo-disconnectedtime) · [UO.GetPing](IT-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag) · [UO.GameServerIPString](IT-UO-Topic-client-connection#uo-gameserveripstring) · [UO.ShardName](IT-UO-Topic-client-connection#uo-shardname) · [UO.ShardPath](IT-UO-Topic-client-connection#uo-shardpath) · [UO.GetCharsListForShard](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [UO.Resend](IT-UO-Topic-client-connection#uo-resend) · [UO.CloseUO](IT-UO-Topic-client-connection#uo-closeuo)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Connected

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-client-connection#uo-connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-client-connection#uo-gameserveripstring)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

## Riferimento completo dei comandi

---

<a name="uo-checklag"></a>
## UO.CheckLag

[Українська](UO-Topic-client-connection#uo-checklag) · [Русский](RU-UO-Topic-client-connection#uo-checklag) · [English](EN-UO-Topic-client-connection#uo-checklag) · [Deutsch](DE-UO-Topic-client-connection#uo-checklag) · [Français](FR-UO-Topic-client-connection#uo-checklag) · [Italiano](IT-UO-Topic-client-connection#uo-checklag) · [Español](ES-UO-Topic-client-connection#uo-checklag) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-checklag) · [日本語](JA-UO-Topic-client-connection#uo-checklag) · [한국어](KO-UO-Topic-client-connection#uo-checklag)

<a name="uo-checklag-firme-c"></a>
### Firme C#

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Controlla se è stata ricevuta una nuova risposta dal server di gioco entro il tempo assegnato. Utile prima di continuare lo script dopo un ritardo di rete.

<a name="uo-checklag-parametri"></a>
### Parametri

- `timeout` — timeout / timeoutMS — tempo di attesa per un tentativo in millisecondi, convertito in int. Un valore negativo è limitato a zero. Con 0 si può inviare la richiesta, ma non si attende risposta; Non è un timeout infinito.
- `timeoutMS` — timeout / timeoutMS — tempo di attesa per un tentativo in millisecondi, convertito in int. Un valore negativo è limitato a zero. Con 0 si può inviare la richiesta, ma non si attende risposta; Non è un timeout infinito.
- `retries` - tentativi - Numero TOTALE di tentativi, non il numero di ripetizioni aggiuntive. Converte in int ed è limitato dal basso a uno. Ad esempio, (250, 3) - fino a tre tentativi a 250 ms; una risposta positiva completa il controllo in anticipo.

<a name="uo-checklag-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - nuova risposta ricevuta; 0 (condizione non soddisfatta) - la richiesta è impossibile o il tempo limite è scaduto. Registrazione del singolo parametro object? in realtà restituisce questo int. Questo non è il valore del ping o il numero di tentativi.

<a name="uo-checklag-comportamento"></a>
### Comportamento

- CheckLag() effettua un tentativo, aspettando fino a 10000 ms. CheckLag(timeoutMS) - un tentativo con l'aspettativa specificata. CheckLag(timeout, tentativi) ripete il controllo fino all'esaurimento del successo o fino all'esaurimento del numero totale di tentativi.
- L'attesa ritarda lo script chiamante anziché confermare l'azione di gioco. Il comando non si riconnette e non modifica le impostazioni di rete. Il server potrebbe non rispondere all'eco: il guasto di per sé non dimostra che la connessione si è interrotta. La tempistica dipende anche dalla programmazione dei flussi; Non chiamare il controllo attivo su ogni frame. L'arresto dello script interrompe l'attesa.
- [UO.GetPing](IT-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](IT-UO-Topic-client-connection#uo-isonline)

<a name="uo-checklag-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-checklag-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="uo-checklag-1-checklag---1---sceneggiatura-diretta"></a>
#### 1. CheckLag - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Un modulo senza parametri può attendere fino a 10 secondi. true significa una nuova risposta eco. Nascondersi viene richiamato da un comando separato e può essere ignorato dalle meccaniche di gioco.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-2-checklag--2--funzione-di-script"></a>
#### 2. CheckLag — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- 250 — in attesa di un tentativo, 3 — tentativi totali. In caso di successo, non verranno effettuati ulteriori tentativi; con 0 lo script non prosegue. Questa non è una misurazione del ping 250 ms o tre ripetizioni aggiuntive.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-3-checklag---3---classe-dello-scenario"></a>
#### 3. CheckLag - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanContinue(timeoutMs, tentativi) controlla prima UO.IsOnline, quindi l'ultima risposta. false e 0 sono equivalenti per questo predicato. I tentativi 500 ms e 2 sono specificati separatamente; La funzione non attiva la riconnessione automatica.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-checklag-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](IT-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](IT-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Parametri:** `timeoutMS` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](IT-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Parametri:** `timeout` (Any), `retries` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](IT-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](IT-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeuo"></a>
## UO.CloseUO

[Українська](UO-Topic-client-connection#uo-closeuo) · [Русский](RU-UO-Topic-client-connection#uo-closeuo) · [English](EN-UO-Topic-client-connection#uo-closeuo) · [Deutsch](DE-UO-Topic-client-connection#uo-closeuo) · [Français](FR-UO-Topic-client-connection#uo-closeuo) · [Italiano](IT-UO-Topic-client-connection#uo-closeuo) · [Español](ES-UO-Topic-client-connection#uo-closeuo) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-closeuo) · [日本語](JA-UO-Topic-client-connection#uo-closeuo) · [한국어](KO-UO-Topic-client-connection#uo-closeuo)

<a name="uo-closeuo-firme-c"></a>
### Firme C#

```csharp
void UO.CloseUO();
```

Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.

<a name="uo-closeuo-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-closeuo-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-closeuo-comportamento"></a>
### Comportamento

- CloseUO viene inviato allo stesso bridge.CloseHandle. L'uscita viene eseguita nel thread del gioco; se manca Client.Game, non viene eseguita alcuna azione. Il comando non è l'arresto di un gump separato.

<a name="uo-closeuo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-closeuo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="uo-closeuo-1-termina-client---script-diretto"></a>
#### 1. Termina client - Script diretto

**Parametri e flusso di esecuzione:**

- La chiamata richiede la chiusura dell'applicazione client.

```csharp
UO.CloseUO();
```

<a name="uo-closeuo-2-condizione-di-terminazione-esplicita---funzione-dello-script"></a>
#### 2. Condizione di terminazione esplicita - funzione dello script

**Parametri e flusso di esecuzione:**

- L'esempio mostra una condizione controllata; il valore 0 mantiene il client aperto.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeuo-3-procedura-di-completamento---classe-di-script"></a>
#### 3. Procedura di completamento - Classe di script

**Parametri e flusso di esecuzione:**

- Un helper completamente dichiarato consente l'abilitazione esplicita dell'uscita.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeuo-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](IT-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connect"></a>
## UO.Connect

[Українська](UO-Topic-client-connection#uo-connect) · [Русский](RU-UO-Topic-client-connection#uo-connect) · [English](EN-UO-Topic-client-connection#uo-connect) · [Deutsch](DE-UO-Topic-client-connection#uo-connect) · [Français](FR-UO-Topic-client-connection#uo-connect) · [Italiano](IT-UO-Topic-client-connection#uo-connect) · [Español](ES-UO-Topic-client-connection#uo-connect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connect) · [日本語](JA-UO-Topic-client-connection#uo-connect) · [한국어](KO-UO-Topic-client-connection#uo-connect)

<a name="uo-connect-firme-c"></a>
### Firme C#

```csharp
void UO.Connect();
```

Richiede la connessione o la riconnessione della sessione client corrente.

<a name="uo-connect-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-connect-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-connect-comportamento"></a>
### Comportamento

- In una sessione manager, chiama SessionControl.RequestConnect. Nel client autonomo, la connessione attiva/preparata viene lasciata invariata.
- Per GameScene prevede una riconnessione salvata per non cambiare scena durante il suo Aggiornamento. LoginScene utilizza l'account corrente e la password salvata, attiva la riconnessione e chiama Connect con il frammento/personaggio ricordato anche quando la riconnessione automatica è disattivata.
- La squadra non aspetta di entrare nel mondo. Controllare UO.Connected dopo un'attesa separata se ulteriori azioni richiedono una connessione.

<a name="uo-connect-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-connect-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

<a name="uo-connect-1-connetti-script-diretto"></a>
#### 1. Connetti: script diretto

**Parametri e flusso di esecuzione:**

- La chiamata avvia solo una connessione.

```csharp
UO.Connect();
```

<a name="uo-connect-2-connetti-quando-non-cè-connessione---funzione-script"></a>
#### 2. Connetti quando non c'è connessione - funzione script

**Parametri e flusso di esecuzione:**

- La verifica può evitare una nuova richiesta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connect-3-controlla-lo-stato-più-tardi---classe-di-script"></a>
#### 3. Controlla lo stato più tardi - Classe di script

**Parametri e flusso di esecuzione:**

- L'attesa 1000 ms non garantisce l'ingresso; l'output mostra il flag corrente effettivo.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connect-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-connect-uoconnect--uoconnect"></a>
#### `UO.Connect()` — `UO.Connect()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](IT-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connected"></a>
## UO.Connected

[Українська](UO-Topic-client-connection#uo-connected) · [Русский](RU-UO-Topic-client-connection#uo-connected) · [English](EN-UO-Topic-client-connection#uo-connected) · [Deutsch](DE-UO-Topic-client-connection#uo-connected) · [Français](FR-UO-Topic-client-connection#uo-connected) · [Italiano](IT-UO-Topic-client-connection#uo-connected) · [Español](ES-UO-Topic-client-connection#uo-connected) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connected) · [日本語](JA-UO-Topic-client-connection#uo-connected) · [한국어](KO-UO-Topic-client-connection#uo-connected)

<a name="uo-connected-firme-c"></a>
### Firme C#

```csharp
dynamic UO.Connected();
```

Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.

<a name="uo-connected-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-connected-valore-restituito"></a>
### Valore restituito

int. 1 - c'è un giocatore, una carta caricata e una presa di gioco attiva contemporaneamente; altrimenti 0. Una finestra client aperta, un elenco di caratteri o una connessione TCP in fase di accesso non significa 1. Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-connected-comportamento"></a>
### Comportamento

- Non ci sono parametri: serial, type, nome del carattere e IP non possono essere trasferiti. UO.Online(), UO.Connected() e UO.IsOnline() controllano la stessa cosa. Questo è lo stato del proprietario della sessione specificata, non di un altro profilo manager.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

<a name="uo-connected-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-connected-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connected-1-non-eseguire-labilità-di-gioco-offline-script-diretto"></a>
#### 1. Non eseguire l'abilità di gioco offline: script diretto

**Parametri e flusso di esecuzione:**

- false è equivalente a 0. return termina Main su UseSkill. Nascondersi è l'unico parametro di UseSkill, il nome dell'abilità. Con 1 lo script chiede solo di utilizzare l'abilità; il risultato dipende dallo stato del personaggio e del server.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-2-richiedi-connessione-in-assenza-di-connessione---funzione-script"></a>
#### 2. Richiedi connessione in assenza di connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il confronto con 0 controlla la connessione corrente, non l'impostazione di riconnessione automatica. Connect senza argomenti utilizza le impostazioni salvate e non attende il completamento del login. La ripetizione di un comando durante un accesso già avviato non dovrebbe creare una seconda sessione.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-3-attendi-che-il-mondo-sia-pronto-con-un-limite-di-tempo---lezione-di-scenario"></a>
#### 3. Attendi che il mondo sia pronto con un limite di tempo - lezione di scenario

**Parametri e flusso di esecuzione:**

- WaitForWorld(timeoutMs) è una funzione definita dall'utente completamente mostrata, non un comando integrato. 5000 — budget in ms, UO.Wait(50) — intervallo di controllo. Un valore negativo dà false; 0 consente solo un mondo già pronto. Timer misura i secondi, quindi la differenza viene moltiplicata per 1000. La pausa automatica deve essere disattivata in anticipo, altrimenti Principale esce. La funzione non richiama Connect e non cancella l'input avviato allo scadere del tempo.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connected-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-connected-uoconnected--uoconnected"></a>
#### `UO.Connected()` — `UO.Connected()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connectedtime"></a>
## UO.ConnectedTime

[Українська](UO-Topic-client-connection#uo-connectedtime) · [Русский](RU-UO-Topic-client-connection#uo-connectedtime) · [English](EN-UO-Topic-client-connection#uo-connectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-connectedtime) · [Français](FR-UO-Topic-client-connection#uo-connectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-connectedtime) · [Español](ES-UO-Topic-client-connection#uo-connectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connectedtime) · [日本語](JA-UO-Topic-client-connection#uo-connectedtime) · [한국어](KO-UO-Topic-client-connection#uo-connectedtime)

<a name="uo-connectedtime-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ConnectedTime();
```

Restituisce il timbro del calendario dell'ultimo ingresso riuscito del personaggio nel mondo. Ti aiuta a capire se la connessione è cambiata durante l'attesa o la pausa prima di continuare la stessa attività.

<a name="uo-connectedtime-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-connectedtime-valore-restituito"></a>
### Valore restituito

double: numero di giorni da 1899-12-30, parte frazionaria - ora del giorno (OLE Data di automazione). 0 significa che questo proprietario della sessione non è ancora entrato nel mondo. Dopo la disconnessione viene mantenuto l'ultimo contrassegno immesso. Non si tratta di un bool o di una durata in secondi.

<a name="uo-connectedtime-comportamento"></a>
### Comportamento

- Non ci sono argomenti. La cronologia è comune per gli script dello stesso proprietario della sessione: avvio ritardato, pausa e chiusura IDE non cambiano i contrassegni. Un nuovo processo di sessione inizia una nuova storia; non è un registro di tutte le connessioni.
- Un tentativo di accesso fallito senza che il personaggio appaia nel mondo non è considerato un accesso riuscito. I controlli offline ripetuti non modificano l'orario di spegnimento. Per lo stato corrente, utilizzare UO.Connected() anziché una data diversa da zero.
- Gli orologi vengono presi dall'orologio locale del computer. La differenza moltiplicata per 86400 dà i secondi di calendario; La modifica dell'orologio/fuso orario potrebbe distorcere i risultati. Per i timeout, utilizzare monotonico Timer(). Le singole chiamate non formano un'istantanea atomica; lo stesso segno non è una connessione ID univoca.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

<a name="uo-connectedtime-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-connectedtime-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connectedtime-1-richiedi-il-primo-input-script-diretto"></a>
#### 1. Richiedi il primo input: script diretto

**Parametri e flusso di esecuzione:**

- 0 controlla l'assenza di input in questo particolare processo. Connect utilizza il profilo salvato e richiede solo il login. Questo esempio non ripristina intenzionalmente una connessione già terminata.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-2-reimposta-il-target-previsto-dopo-il-nuovo-accesso---funzione-script"></a>
#### 2. Reimposta il target previsto dopo il nuovo accesso - funzione script

**Parametri e flusso di esecuzione:**

- 30.0 — monitoraggio del budget in pochi secondi Timer; 250 — intervallo UO.Wait in ms. Dopo aver modificato il contrassegno di immissione, CancelWaitTarget cancella il target differito precedente. Se non c'è nessun nuovo input, il ciclo termina senza questa azione.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-3-testare-la-connessione-prima-di-continuare---classe-di-script"></a>
#### 3. Testare la connessione prima di continuare - Classe di script

**Parametri e flusso di esecuzione:**

- SameConnection(login) restituisce bool. Salviamo il contrassegno, aspettiamo 500 ms, quindi vietiamo la continuazione se non c'è connessione o se l'ingresso cambia. Si tratta di un nuovo test e non di una garanzia della futura disponibilità del server.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connectedtime-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](IT-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnect"></a>
## UO.Disconnect

[Українська](UO-Topic-client-connection#uo-disconnect) · [Русский](RU-UO-Topic-client-connection#uo-disconnect) · [English](EN-UO-Topic-client-connection#uo-disconnect) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnect) · [Français](FR-UO-Topic-client-connection#uo-disconnect) · [Italiano](IT-UO-Topic-client-connection#uo-disconnect) · [Español](ES-UO-Topic-client-connection#uo-disconnect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnect) · [日本語](JA-UO-Topic-client-connection#uo-disconnect) · [한국어](KO-UO-Topic-client-connection#uo-disconnect)

<a name="uo-disconnect-firme-c"></a>
### Firme C#

```csharp
void UO.Disconnect();
```

Disconnette il trasporto client corrente o installato e prepara gli script per la riconnessione.

<a name="uo-disconnect-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-disconnect-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-disconnect-comportamento"></a>
### Comportamento

- Se la riconnessione automatica è disattivata, BeginScriptControlledDisconnect salva l'operatore che effettua la chiamata per UO.Connect successivo. La sessione del manager riceve RequestDisconnect.
- Il client autonomo chiama Socket.Disconnect e PrepareForReconnect. Quando la riconnessione globale è abilitata, pianifica esplicitamente la transizione della scena salvata. In LoginScene cancella il popup e restituisce Main.
- Il ritorno a void non riporta il risultato della riconnessione. Lo stato della connessione viene letto separatamente; Le impostazioni di riconnessione automatica possono avviare un nuovo accesso.

<a name="uo-disconnect-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-disconnect-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

<a name="uo-disconnect-1-disconnetti-sessione---script-diretto"></a>
#### 1. Disconnetti sessione - script diretto

**Parametri e flusso di esecuzione:**

- Il comando annulla sia il trasporto attivo che quello installato.

```csharp
UO.Disconnect();
```

<a name="uo-disconnect-2-riconnessione-esplicita---funzione-script"></a>
#### 2. Riconnessione esplicita - funzione script

**Parametri e flusso di esecuzione:**

- Con AR disattivato, l'operatore chiamante può raggiungere Connect da solo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-disconnect-3-disabilita-solo-la-sessione-connessa---classe-script"></a>
#### 3. Disabilita solo la sessione connessa - classe script

**Parametri e flusso di esecuzione:**

- La condizione utilizza un flag locale per la sessione corrente.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnect-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-disconnect-uodisconnect--uodisconnect"></a>
#### `UO.Disconnect()` — `UO.Disconnect()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](IT-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnectedtime"></a>
## UO.DisconnectedTime

[Українська](UO-Topic-client-connection#uo-disconnectedtime) · [Русский](RU-UO-Topic-client-connection#uo-disconnectedtime) · [English](EN-UO-Topic-client-connection#uo-disconnectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnectedtime) · [Français](FR-UO-Topic-client-connection#uo-disconnectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-disconnectedtime) · [Español](ES-UO-Topic-client-connection#uo-disconnectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime) · [日本語](JA-UO-Topic-client-connection#uo-disconnectedtime) · [한국어](KO-UO-Topic-client-connection#uo-disconnectedtime)

<a name="uo-disconnectedtime-firme-c"></a>
### Firme C#

```csharp
dynamic UO.DisconnectedTime();
```

Restituisce il timbro del calendario dell'ultima volta che la connessione al gioco è stata persa. È necessario per diagnosticare un'interruzione e stimare la durata di una connessione completata e non per determinare il numero di tentativi di accesso.

<a name="uo-disconnectedtime-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-disconnectedtime-valore-restituito"></a>
### Valore restituito

double: numero di giorni da 1899-12-30 con parte frazionaria del giorno. Dopo l'interruzione: il momento in cui il cliente ha notato l'interruzione; prima della prima interruzione è l'ora in cui è stato creato il proprietario della sessione. Questo non è un flag offline e nemmeno i millisecondi.

<a name="uo-disconnectedtime-comportamento"></a>
### Comportamento

- Non ci sono argomenti. La cronologia è comune per gli script dello stesso proprietario della sessione: avvio ritardato, pausa e chiusura IDE non cambiano i contrassegni. Un nuovo processo di sessione inizia una nuova storia; non è un registro di tutte le connessioni.
- Un tentativo di accesso fallito senza che il personaggio appaia nel mondo non è considerato un accesso riuscito. I controlli offline ripetuti non modificano l'orario di spegnimento. Per lo stato corrente, utilizzare UO.Connected() anziché una data diversa da zero.
- Gli orologi vengono presi dall'orologio locale del computer. La differenza moltiplicata per 86400 dà i secondi di calendario; La modifica dell'orologio/fuso orario potrebbe distorcere i risultati. Per i timeout, utilizzare monotonico Timer(). Le singole chiamate non formano un'istantanea atomica; lo stesso segno non è una connessione ID univoca.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

<a name="uo-disconnectedtime-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-disconnectedtime-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-disconnectedtime-1-stimare-la-durata-di-una-connessione-completata---script-diretto"></a>
#### 1. Stimare la durata di una connessione completata - script diretto

**Parametri e flusso di esecuzione:**

- CompletedConnectionSeconds() restituisce secondi o -1 se non c'è alcuna connessione completata o l'input è cambiato tra una lettura e l'altra. 86400 — secondi in un giorno. Viene ricalcolata solo l'ultima coppia ingresso/interruzione; La funzione non riepiloga la cronologia di tutte le sessioni.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-2-richiedi-laccesso-dopo-una-breve-attesa-offline---funzione-script"></a>
#### 2. Richiedi l'accesso dopo una breve attesa offline - funzione script

**Parametri e flusso di esecuzione:**

- Quando la pausa automatica è abilitata, questo controller si chiude immediatamente; Per funzionare offline deve essere disattivato in anticipo. Dopo UO.Wait(1000) offline e il segno di interruzione precedente vengono nuovamente controllati. Connect non garantisce il successo e non sostituisce l'impostazione di riconnessione automatica.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-3-notare-linterruzione-tra-i-controlli---classe-di-script"></a>
#### 3. Notare l'interruzione tra i controlli - classe di script

**Parametri e flusso di esecuzione:**

- Il confronto con previousLoss rileva una pausa anche dopo che il rientro è già avvenuto. 30 monitoraggio del limite dei secondi mentre lo script è in esecuzione, WaitAsync(250) libera il thread tra i controlli. È possibile combinare più interruzioni in un'unica notifica.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnectedtime-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-disconnectedtime-uodisconnectedtime--uodisconnectedtime"></a>
#### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](IT-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gameserveripstring"></a>
## UO.GameServerIPString

[Українська](UO-Topic-client-connection#uo-gameserveripstring) · [Русский](RU-UO-Topic-client-connection#uo-gameserveripstring) · [English](EN-UO-Topic-client-connection#uo-gameserveripstring) · [Deutsch](DE-UO-Topic-client-connection#uo-gameserveripstring) · [Français](FR-UO-Topic-client-connection#uo-gameserveripstring) · [Italiano](IT-UO-Topic-client-connection#uo-gameserveripstring) · [Español](ES-UO-Topic-client-connection#uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring) · [日本語](JA-UO-Topic-client-connection#uo-gameserveripstring) · [한국어](KO-UO-Topic-client-connection#uo-gameserveripstring)

<a name="uo-gameserveripstring-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GameServerIPString();
```

Legge l'indirizzo del server configurato dalle impostazioni globali del client.

<a name="uo-gameserveripstring-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-gameserveripstring-valore-restituito"></a>
### Valore restituito

string — Impostazioni.GlobalSettings.IP o una stringa vuota se non è presente alcun valore.

<a name="uo-gameserveripstring-comportamento"></a>
### Comportamento

- GameServerAddress nel bridge corrente legge l'impostazione globale IP. Questa non è una richiesta DNS/network, né controlla l'indirizzo effettivo del peer; una sessione del gestore può avere i propri parametri di connessione.

<a name="uo-gameserveripstring-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-gameserveripstring-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gameserveripstring-1-leggi-lindirizzo---script-diretto"></a>
#### 1. Leggi l'indirizzo - script diretto

**Parametri e flusso di esecuzione:**

- Viene restituita l'impostazione globale corrente IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="uo-gameserveripstring-2-verifica-lindirizzo-vuoto---funzione-script"></a>
#### 2. Verifica l'indirizzo vuoto - funzione script

**Parametri e flusso di esecuzione:**

- Un valore vuoto indica nessuna configurazione e non un errore di rete misurato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gameserveripstring-3-salva-istantanea-classe-di-script"></a>
#### 3. Salva istantanea: classe di script

**Parametri e flusso di esecuzione:**

- La variabile memorizza la stringa ottenuta dalla prima chiamata.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gameserveripstring-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](IT-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcharslistforshard"></a>
## UO.GetCharsListForShard

[Українська](UO-Topic-client-connection#uo-getcharslistforshard) · [Русский](RU-UO-Topic-client-connection#uo-getcharslistforshard) · [English](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [Deutsch](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [Français](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [Italiano](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [Español](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard) · [日本語](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [한국어](KO-UO-Topic-client-connection#uo-getcharslistforshard)

<a name="uo-getcharslistforshard-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetCharsListForShard();
```

Restituisce i nomi dei personaggi dello shard corrente noto al client.

<a name="uo-getcharslistforshard-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getcharslistforshard-valore-restituito"></a>
### Valore restituito

Matrice di stringhe. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.

<a name="uo-getcharslistforshard-comportamento"></a>
### Comportamento

- La sessione del manager recita SessionControl.Characters. In modalità standalone, LastCharacterManager viene utilizzato prima per account/server; se la lista è vuota, leggi LoginScene.Caratteri senza nomi vuoti; quindi l'attuale Player.Name viene utilizzato come unico elemento.
- Questi sono nomi famosi a livello locale; il comando non richiede un elenco completo dal server e non garantisce l'aggiornamento della cache.

<a name="uo-getcharslistforshard-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getcharslistforshard-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcharslistforshard-1-nomi-stampati-scrittura-diretta"></a>
#### 1. Nomi stampati: scrittura diretta

**Parametri e flusso di esecuzione:**

- Il ciclo opera su un array effettivo di nomi noti.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcharslistforshard-2-primo-nome-conosciuto-funzione-dello-script"></a>
#### 2. Primo nome conosciuto: funzione dello script

**Parametri e flusso di esecuzione:**

- L'indice 0 viene utilizzato solo per un array non vuoto.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcharslistforshard-3-numero-di-nomi---classe-di-script"></a>
#### 3. Numero di nomi - classe di script

**Parametri e flusso di esecuzione:**

- La dimensione dell'elenco non indica il numero di slot account sul server.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcharslistforshard-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](IT-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getping"></a>
## UO.GetPing

[Українська](UO-Topic-client-connection#uo-getping) · [Русский](RU-UO-Topic-client-connection#uo-getping) · [English](EN-UO-Topic-client-connection#uo-getping) · [Deutsch](DE-UO-Topic-client-connection#uo-getping) · [Français](FR-UO-Topic-client-connection#uo-getping) · [Italiano](IT-UO-Topic-client-connection#uo-getping) · [Español](ES-UO-Topic-client-connection#uo-getping) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getping) · [日本語](JA-UO-Topic-client-connection#uo-getping) · [한국어](KO-UO-Topic-client-connection#uo-getping)

<a name="uo-getping-firme-c"></a>
### Firme C#

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Legge il ritardo di risposta del server di gioco. Senza discussione, utilizza l'ultima dimensione; con un timeout richiede una nuova risposta.

<a name="uo-getping-parametri"></a>
### Parametri

- `timeout` — timeout / timeoutMS — tempo di attesa per un tentativo in millisecondi, convertito in int. Un valore negativo è limitato a zero. Con 0 si può inviare la richiesta, ma non si attende risposta; Non è un timeout infinito.

<a name="uo-getping-valore-restituito"></a>
### Valore restituito

int, millisecondi. Valore >= 0 – misura; Sono accettabili anche 0 ms. -1 - nessuna misurazione: per un modulo con un argomento, la richiesta non è stata completata o la risposta non è stata ricevuta in tempo. Questo NON è bool; 0 non può essere considerato un fallimento e -1 un successo.

<a name="uo-getping-comportamento"></a>
### Comportamento

- GetPing() non invia nulla e legge immediatamente l'ultimo ServerPing. Il vecchio valore di per sé non dimostra che la connessione ora funzioni. Questa è l'ultima misurazione dell'eco del server, non il ping dell'indicatore TCP livellato/backup e non il ping ICMP (host). GetPing(timeout) attende una nuova risposta e quindi legge l'ultima misurazione del server.
- L'attesa ritarda lo script chiamante anziché confermare l'azione di gioco. Il comando non si riconnette e non modifica le impostazioni di rete. Il server potrebbe non rispondere all'eco: il guasto di per sé non dimostra che la connessione si è interrotta. La tempistica dipende anche dalla programmazione dei flussi; Non chiamare il controllo attivo su ogni frame. L'arresto dello script interrompe l'attesa.
- [UO.GetPing](IT-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](IT-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](IT-UO-Topic-client-connection#uo-isonline)

<a name="uo-getping-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getping-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="uo-getping-1-getping---1---sceneggiatura-diretta"></a>
#### 1. GetPing - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Leggi la cache senza una nuova richiesta di rete. L'esempio seleziona 50 o 200 ms per attendere lo script stesso a una soglia di 250 ms. La dimensione sconosciuta viene elaborata separatamente. Questi numeri rappresentano un'impostazione di esempio, non un limite universale del server.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-2-getping--2--funzione-di-script"></a>
#### 2. GetPing — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- 1000: attesa massima per una nuova risposta in millisecondi. A -1 la procedura termina. Se la misurazione ha esito positivo viene richiesto di nascondere; una risposta eco non dimostra l'uso riuscito dell'abilità.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-3-getping---3---classe-dello-scenario"></a>
#### 3. GetPing - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- MeanPing(campioni, timeoutMs) mostrato per intero: 3 tentativi a 500 ms; le misurazioni non riuscite sono escluse dalla media. Se non ce ne sono di riusciti, viene restituito -1. campioni limitati a 1–10; UO.Wait(100) riduce il tasso di richieste tra i tentativi.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getping-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](IT-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](IT-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Parametri:** `timeout` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](IT-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](IT-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isonline"></a>
## UO.IsOnline

[Українська](UO-Topic-client-connection#uo-isonline) · [Русский](RU-UO-Topic-client-connection#uo-isonline) · [English](EN-UO-Topic-client-connection#uo-isonline) · [Deutsch](DE-UO-Topic-client-connection#uo-isonline) · [Français](FR-UO-Topic-client-connection#uo-isonline) · [Italiano](IT-UO-Topic-client-connection#uo-isonline) · [Español](ES-UO-Topic-client-connection#uo-isonline) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-isonline) · [日本語](JA-UO-Topic-client-connection#uo-isonline) · [한국어](KO-UO-Topic-client-connection#uo-isonline)

<a name="uo-isonline-firme-c"></a>
### Firme C#

```csharp
int UO.IsOnline();
```

Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.

<a name="uo-isonline-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-isonline-valore-restituito"></a>
### Valore restituito

int. 1 - c'è un giocatore, una carta caricata e una presa di gioco attiva contemporaneamente; altrimenti 0. Una finestra client aperta, un elenco di caratteri o una connessione TCP in fase di accesso non significa 1. Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-isonline-comportamento"></a>
### Comportamento

- Non ci sono parametri: serial, type, nome del carattere e IP non possono essere trasferiti. UO.Online(), UO.Connected() e UO.IsOnline() controllano la stessa cosa. Questo è lo stato del proprietario della sessione specificata, non di un altro profilo manager.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

<a name="uo-isonline-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isonline-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="uo-isonline-1-non-eseguire-labilità-di-gioco-offline-script-diretto"></a>
#### 1. Non eseguire l'abilità di gioco offline: script diretto

**Parametri e flusso di esecuzione:**

- false è equivalente a 0. return termina Main su UseSkill. Nascondersi è l'unico parametro di UseSkill, il nome dell'abilità. Con 1 lo script chiede solo di utilizzare l'abilità; il risultato dipende dallo stato del personaggio e del server.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-2-richiedi-connessione-in-assenza-di-connessione---funzione-script"></a>
#### 2. Richiedi connessione in assenza di connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il confronto con 0 controlla la connessione corrente, non l'impostazione di riconnessione automatica. Connect senza argomenti utilizza le impostazioni salvate e non attende il completamento del login. La ripetizione di un comando durante un accesso già avviato non dovrebbe creare una seconda sessione.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-3-attendi-che-il-mondo-sia-pronto-con-un-limite-di-tempo---lezione-di-scenario"></a>
#### 3. Attendi che il mondo sia pronto con un limite di tempo - lezione di scenario

**Parametri e flusso di esecuzione:**

- WaitForWorld(timeoutMs) è una funzione definita dall'utente completamente mostrata, non un comando integrato. 5000 — budget in ms, UO.Wait(50) — intervallo di controllo. Un valore negativo dà false; 0 consente solo un mondo già pronto. Timer misura i secondi, quindi la differenza viene moltiplicata per 1000. La pausa automatica deve essere disattivata in anticipo, altrimenti Principale esce. La funzione non richiama Connect e non cancella l'input avviato allo scadere del tempo.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isonline-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](IT-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-online"></a>
## UO.Online

[Українська](UO-Topic-client-connection#uo-online) · [Русский](RU-UO-Topic-client-connection#uo-online) · [English](EN-UO-Topic-client-connection#uo-online) · [Deutsch](DE-UO-Topic-client-connection#uo-online) · [Français](FR-UO-Topic-client-connection#uo-online) · [Italiano](IT-UO-Topic-client-connection#uo-online) · [Español](ES-UO-Topic-client-connection#uo-online) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-online) · [日本語](JA-UO-Topic-client-connection#uo-online) · [한국어](KO-UO-Topic-client-connection#uo-online)

<a name="uo-online-firme-c"></a>
### Firme C#

```csharp
int UO.Online();
```

Controlla se la sessione corrente è nel mondo di gioco e se la sua connessione di gioco è aperta. Utilizzare prima di un'azione del personaggio o mentre si attende l'ingresso.

<a name="uo-online-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-online-valore-restituito"></a>
### Valore restituito

int. 1 - c'è un giocatore, una carta caricata e una presa di gioco attiva contemporaneamente; altrimenti 0. Una finestra client aperta, un elenco di caratteri o una connessione TCP in fase di accesso non significa 1. Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-online-comportamento"></a>
### Comportamento

- Non ci sono parametri: serial, type, nome del carattere e IP non possono essere trasferiti. UO.Online(), UO.Connected() e UO.IsOnline() controllano la stessa cosa. Questo è lo stato del proprietario della sessione specificata, non di un altro profilo manager.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.
- UO.Wait impiega millisecondi. La pausa automatica quando si perde la connessione e la pausa manuale ritardano l'esecuzione degli esempi: il controllo del timeout continuerà solo dopo la rimozione della pausa. Questi comandi non riattivano la pausa e non abilitano la riconnessione automatica.

<a name="uo-online-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-online-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="uo-online-1-non-eseguire-labilità-di-gioco-offline-script-diretto"></a>
#### 1. Non eseguire l'abilità di gioco offline: script diretto

**Parametri e flusso di esecuzione:**

- false è equivalente a 0. return termina Main su UseSkill. Nascondersi è l'unico parametro di UseSkill, il nome dell'abilità. Con 1 lo script chiede solo di utilizzare l'abilità; il risultato dipende dallo stato del personaggio e del server.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-2-richiedi-connessione-in-assenza-di-connessione---funzione-script"></a>
#### 2. Richiedi connessione in assenza di connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il confronto con 0 controlla la connessione corrente, non l'impostazione di riconnessione automatica. Connect senza argomenti utilizza le impostazioni salvate e non attende il completamento del login. La ripetizione di un comando durante un accesso già avviato non dovrebbe creare una seconda sessione.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-3-attendi-che-il-mondo-sia-pronto-con-un-limite-di-tempo---lezione-di-scenario"></a>
#### 3. Attendi che il mondo sia pronto con un limite di tempo - lezione di scenario

**Parametri e flusso di esecuzione:**

- WaitForWorld(timeoutMs) è una funzione definita dall'utente completamente mostrata, non un comando integrato. 5000 — budget in ms, UO.Wait(50) — intervallo di controllo. Un valore negativo dà false; 0 consente solo un mondo già pronto. Timer misura i secondi, quindi la differenza viene moltiplicata per 1000. La pausa automatica deve essere disattivata in anticipo, altrimenti Principale esce. La funzione non richiama Connect e non cancella l'input avviato allo scadere del tempo.
- Il comando legge solo lo stato locale. Non invia ping, non si connette, non si ferma e non controlla la disponibilità di Internet. Dopo la lettura, la connessione potrebbe cambiare; 1 non garantisce il successo dell'azione successiva.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-online-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C.md#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resend"></a>
## UO.Resend

[Українська](UO-Topic-client-connection#uo-resend) · [Русский](RU-UO-Topic-client-connection#uo-resend) · [English](EN-UO-Topic-client-connection#uo-resend) · [Deutsch](DE-UO-Topic-client-connection#uo-resend) · [Français](FR-UO-Topic-client-connection#uo-resend) · [Italiano](IT-UO-Topic-client-connection#uo-resend) · [Español](ES-UO-Topic-client-connection#uo-resend) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-resend) · [日本語](JA-UO-Topic-client-connection#uo-resend) · [한국어](KO-UO-Topic-client-connection#uo-resend)

<a name="uo-resend-firme-c"></a>
### Firme C#

```csharp
void UO.Resend();
```

Invia una richiesta per risincronizzare il mondo.

<a name="uo-resend-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resend-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-resend-comportamento"></a>
### Comportamento

- Resync invia NetClient.Socket.Send_Resync al thread del gioco. Si tratta di una richiesta di aggiornamento, non di una riconnessione o di una conferma della ricezione dei dati.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-resend-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resend-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

<a name="uo-resend-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Invia una richiesta per risincronizzare il mondo.

```csharp
UO.Resend();
```

<a name="uo-resend-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Resync invia NetClient.Socket.Send_Resync al thread del gioco. Si tratta di una richiesta di aggiornamento, non di una riconnessione o di una conferma della ricezione dei dati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-resend-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resend-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-resend-uoresend--uoresend"></a>
#### `UO.Resend()` — `UO.Resend()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](IT-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardname"></a>
## UO.ShardName

[Українська](UO-Topic-client-connection#uo-shardname) · [Русский](RU-UO-Topic-client-connection#uo-shardname) · [English](EN-UO-Topic-client-connection#uo-shardname) · [Deutsch](DE-UO-Topic-client-connection#uo-shardname) · [Français](FR-UO-Topic-client-connection#uo-shardname) · [Italiano](IT-UO-Topic-client-connection#uo-shardname) · [Español](ES-UO-Topic-client-connection#uo-shardname) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardname) · [日本語](JA-UO-Topic-client-connection#uo-shardname) · [한국어](KO-UO-Topic-client-connection#uo-shardname)

<a name="uo-shardname-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ShardName();
```

Legge il nome del frammento.

<a name="uo-shardname-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-shardname-valore-restituito"></a>
### Valore restituito

string — testo del campo del ponte.ShardName; senza dati disponibili è possibile una stringa vuota. Questo non è un segno di connessione e non è un numerico ID.

<a name="uo-shardname-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility restituisce bridge.ShardName senza modificare la selezione del profilo o del server.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-shardname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-shardname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardname-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge il nome del frammento.

```csharp
var value = UO.ShardName();
UO.Print(value);
```

<a name="uo-shardname-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility restituisce bridge.ShardName senza modificare la selezione del profilo o del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardname-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardname-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-shardname-uoshardname--uoshardname"></a>
#### `UO.ShardName()` — `UO.ShardName()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-9ecd8c4659ef2bff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](IT-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardpath"></a>
## UO.ShardPath

[Українська](UO-Topic-client-connection#uo-shardpath) · [Русский](RU-UO-Topic-client-connection#uo-shardpath) · [English](EN-UO-Topic-client-connection#uo-shardpath) · [Deutsch](DE-UO-Topic-client-connection#uo-shardpath) · [Français](FR-UO-Topic-client-connection#uo-shardpath) · [Italiano](IT-UO-Topic-client-connection#uo-shardpath) · [Español](ES-UO-Topic-client-connection#uo-shardpath) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardpath) · [日本語](JA-UO-Topic-client-connection#uo-shardpath) · [한국어](KO-UO-Topic-client-connection#uo-shardpath)

<a name="uo-shardpath-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ShardPath();
```

Legge il percorso del profilo corrente.

<a name="uo-shardpath-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-shardpath-valore-restituito"></a>
### Valore restituito

string — testo del campo del ponte.CurrentProfilePath; senza dati disponibili è possibile una stringa vuota. Questo non è un segno di connessione e non è un numerico ID.

<a name="uo-shardpath-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility restituisce bridge.CurrentProfilePath senza modificare la selezione del profilo o del server.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

<a name="uo-shardpath-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-shardpath-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ShardPath();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardpath-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge il percorso del profilo corrente.

```csharp
var value = UO.ShardPath();
UO.Print(value);
```

<a name="uo-shardpath-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility restituisce bridge.CurrentProfilePath senza modificare la selezione del profilo o del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardPath();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardpath-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        var before = UO.ShardPath();
        UO.Wait(500);
        var after = UO.ShardPath();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardpath-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-shardpath-uoshardpath--uoshardpath"></a>
#### `UO.ShardPath()` — `UO.ShardPath()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-c573b56e1240b078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
