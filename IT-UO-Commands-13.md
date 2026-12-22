# Comandi UO 13

<a name="entry-api-uo-getresistpoison"></a>

[Українська](UO-Commands-15#entry-api-uo-getresistpoison) · [Русский](RU-UO-Commands-15#entry-api-uo-getresistpoison) · [English](EN-UO-Commands-12#entry-api-uo-getresistpoison) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getresistpoison) · [Français](FR-UO-Commands-13#entry-api-uo-getresistpoison) · [Italiano](IT-UO-Commands-13#entry-api-uo-getresistpoison) · [Español](ES-UO-Commands-13#entry-api-uo-getresistpoison) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresistpoison) · [日本語](JA-UO-Commands-14#entry-api-uo-getresistpoison) · [한국어](KO-UO-Commands-13#entry-api-uo-getresistpoison)

<a name="entry-api-uo-getresistpoison-uogetresistpoison"></a>
## UO.GetResistPoison

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getresistpoison-firme-c"></a>
### Firme C

```csharp
int UO.GetResistPoison();
```

Legge il campo di resistenza del personaggio attuale: veleno.

<a name="entry-api-uo-getresistpoison-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getresistpoison-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-getresistpoison-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PoisonResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getresistpoison-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getresistpoison-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetResistPoison();
UO.Print("GetResistPoison: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresistpoison-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresistpoison-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetResistPoison();
    await Delay(500);
    var after = UO.GetResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getresistpoison-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresistpoison-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getresistpoison-uogetresistpoison--uogetresistpoison"></a>
#### `UO.GetResistPoison()` — `UO.GetResistPoison()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`](IT-Runtime-Helpers-E#helper-ea5977adf2a186ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](IT-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getrun"></a>

<a name="entry-api-uo-getrun-uogetrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="entry-api-uo-getrun-uo-getrun-firme-c"></a>
<a name="entry-api-uo-getrun-firme-c"></a>
### Firme C

```csharp
int UO.GetRun();
int UO.GetRun(object? id);
```

Controlla la bandiera in esecuzione nell'ultima direzione nota mobile.

<a name="entry-api-uo-getrun-uo-getrun-parametri"></a>
<a name="entry-api-uo-getrun-parametri"></a>
### Parametri

- `id` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o il nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. GetRun ha anche la forma GetRun() per self.

<a name="entry-api-uo-getrun-uo-getrun-valore-restituito"></a>
<a name="entry-api-uo-getrun-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo Direction.Running. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-getrun-uo-getrun-comportamento"></a>
<a name="entry-api-uo-getrun-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

<a name="entry-api-uo-getrun-uo-getrun-script-c-autonomi"></a>
<a name="entry-api-uo-getrun-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getrun-uo-getrun-esempio-semplice"></a>
<a name="entry-api-uo-getrun-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="entry-api-uo-getrun-uo-getrun-1-controlla-il-tuo-stato---script-diretto"></a>
<a name="entry-api-uo-getrun-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- L'ultimo flag in esecuzione può essere mantenuto dopo l'arresto. Questa non è l'attività del percorso, non la velocità o il numero di passi rimanenti. Per spostare self usa anche Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-getrun-uo-getrun-2-controlla-la-funzione-script-mobile-selezionata"></a>
<a name="entry-api-uo-getrun-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo Direction.Running. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getrun-uo-getrun-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
<a name="entry-api-uo-getrun-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
#### 3. Confronta lo stato prima e dopo la pausa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait(500): pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due immagini. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrun-uo-getrun-implementazione-del-comando"></a>
<a name="entry-api-uo-getrun-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getrun-uo-getrun-uogetrun--uogetrun"></a>
<a name="entry-api-uo-getrun-uogetrun--uogetrun"></a>
#### `UO.GetRun()` — `UO.GetRun()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](IT-Runtime-Helpers-7#helper-7a1dc780695f5b7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](IT-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a name="entry-api-uo-getrun-uo-getrun-uogetrunid--uogetrunany"></a>
<a name="entry-api-uo-getrun-uogetrunid--uogetrunany"></a>
#### `UO.GetRun(id)` — `UO.GetRun(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetRun`](IT-Runtime-Helpers-B#helper-b08929da7711b8ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](IT-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun(InjectionValue id) => bridge.GetRun(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrun-uo-getrunmounttimer"></a>


<a name="entry-api-uo-getrunmounttimer"></a>

<a name="entry-api-uo-getrunmounttimer-uogetrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-firme-c"></a>
<a name="entry-api-uo-getrunmounttimer-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetRunMountTimer();
```

Mostra l'intervallo configurato di un passo di corsa del cavallo in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-parametri"></a>
<a name="entry-api-uo-getrunmounttimer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-valore-restituito"></a>
<a name="entry-api-uo-getrunmounttimer-valore-restituito"></a>
### Valore restituito

int da 100 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 100. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-comportamento"></a>
<a name="entry-api-uo-getrunmounttimer-comportamento"></a>
### Comportamento

- L'impostazione si applica alla modalità di guida. Il valore standard e minimo consentito è 100 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-script-c-autonomi"></a>
<a name="entry-api-uo-getrunmounttimer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-esempio-semplice"></a>
<a name="entry-api-uo-getrunmounttimer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
<a name="entry-api-uo-getrunmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
#### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetRunMountTimer() viene chiamato senza argomenti. delayMs — intervallo di corsa a cavallo; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
<a name="entry-api-uo-getrunmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
#### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
<a name="entry-api-uo-getrunmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
#### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 100 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetRunMountTimer();
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-implementazione-del-comando"></a>
<a name="entry-api-uo-getrunmounttimer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getrunmounttimer-uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
<a name="entry-api-uo-getrunmounttimer-uogetrunmounttimer--uogetrunmounttimer"></a>
#### `UO.GetRunMountTimer()` — `UO.GetRunMountTimer()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-3#helper-30b91a6684eafd46).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrunmounttimer-uo-getrununmounttimer"></a>


<a name="entry-api-uo-getrununmounttimer"></a>

<a name="entry-api-uo-getrununmounttimer-uogetrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-firme-c"></a>
<a name="entry-api-uo-getrununmounttimer-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetRunUnMountTimer();
```

Mostra l'intervallo configurato di un passo di camminata in millisecondi. Utile per verificare la modalità, stimare i tempi e salvare l'impostazione prima di rallentare temporaneamente.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-parametri"></a>
<a name="entry-api-uo-getrununmounttimer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-valore-restituito"></a>
<a name="entry-api-uo-getrununmounttimer-valore-restituito"></a>
### Valore restituito

int da 200 a 2000 compreso - intervallo configurato in millisecondi. L'impostazione predefinita è 200. Questo è il numero di volte, non true/false, non ID e non il numero di celle passate.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-comportamento"></a>
<a name="entry-api-uo-getrununmounttimer-comportamento"></a>
### Comportamento

- L'impostazione si applica alla modalità camminata. Il valore standard e minimo consentito è 200 ms; il limite superiore è 2000 ms. Le altre tre modalità hanno impostazioni separate.
- Questo è l'intervallo di movimento locale del personaggio, non il ping, FPS, il timeout di ricerca del percorso o la durata misurata del passaggio del server. Aumentando il numero si rallenta il movimento; la diminuzione al di sotto dell'intervallo standard non accelera l'invio dei pacchetti.
- La squadra stessa non inizia a muoversi, non monta sulla cavalcatura e non cambia la modalità camminata/corsa. La modalità viene selezionata durante la guida; anche la modalità di velocità e il volo specificati dal server vengono presi in considerazione dal client.
- L'impostazione è generale per il movimento di questo client: può essere utilizzata dal controllo manuale, dal percorso della mappa e da altri script. Modificandolo temporaneamente, mantiene il valore precedente e lo ripristina dopo l'operazione; non modificare una modalità contemporaneamente da diverse procedure.
- I passi di svolta e deviazione sono diversi dai movimenti normali. La conferma del server, i ritardi di comunicazione e gli ostacoli possono aumentare il tempo effettivo. Il client non invia una serie di passaggi accelerati per recuperare i frame mancanti.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-script-c-autonomi"></a>
<a name="entry-api-uo-getrununmounttimer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-esempio-semplice"></a>
<a name="entry-api-uo-getrununmounttimer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
<a name="entry-api-uo-getrununmounttimer-1-controlla-lintervallo-corrente---script-diretto"></a>
#### 1. Controlla l'intervallo corrente - script diretto

**Parametri e flusso di esecuzione:**

- UO.GetRunUnmountTimer() viene chiamato senza argomenti. delayMs - intervallo di corsa a piedi; le altre modalità non vengono misurate qui.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
<a name="entry-api-uo-getrununmounttimer-2-stimare-il-contributo-dei-ritardi-su-un-percorso-breve---funzione-scenario"></a>
#### 2. Stimare il contributo dei ritardi su un percorso breve - funzione scenario

**Parametri e flusso di esecuzione:**

- passi=5 è il numero di passi da valutare, non un parametro di comando. La moltiplicazione dà solo il contributo dei ritardi configurati; non è una promessa dell'orario di arrivo o un timeout del percorso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
<a name="entry-api-uo-getrununmounttimer-3-rimuovi-il-rallentamento-aggiunto-in-precedenza-la-classe-di-script"></a>
#### 3. Rimuovi il rallentamento aggiunto in precedenza: la classe di script

**Parametri e flusso di esecuzione:**

- precedente viene confrontato con 200 ms. Viene impostato l'intervallo standard, le altre tre modalità vengono salvate. Il personaggio non si sposta da nessuna parte dalla sfida stessa.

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
        var previous = UO.GetRunUnMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-implementazione-del-comando"></a>
<a name="entry-api-uo-getrununmounttimer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getrununmounttimer-uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
<a name="entry-api-uo-getrununmounttimer-uogetrununmounttimer--uogetrununmounttimer"></a>
#### `UO.GetRunUnMountTimer()` — `UO.GetRunUnMountTimer()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-d1ff5c2d53324701).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getrununmounttimer-uo-getwalkmounttimer"></a>


<a name="entry-api-uo-getscriptname"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptname) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptname) · [English](EN-UO-Commands-12#entry-api-uo-getscriptname) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptname) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptname) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptname) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptname) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptname) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptname) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptname)

<a name="entry-api-uo-getscriptname-uogetscriptname"></a>
## UO.GetScriptName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getscriptname-firme-c"></a>
### Firme C

```csharp
string UO.GetScriptName(object? scriptIndex);
```

Legge il nome visualizzato della corsa attiva.

<a name="entry-api-uo-getscriptname-parametri"></a>
### Parametri

- `scriptIndex` - Obbligatorio ScriptIndex - intero, indice da zero a fresco GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

<a name="entry-api-uo-getscriptname-valore-restituito"></a>
### Valore restituito

string: nome visualizzato o "" se non è presente alcun indice. Un lancio esistente può anche avere il nome esplicitamente impostato su una stringa vuota.

<a name="entry-api-uo-getscriptname-comportamento"></a>
### Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- ScriptIndex=0 - il primo lancio corrente, che non necessariamente richiama lo script. SetScriptName modifica il nome visualizzato senza rinominare il file.

<a name="entry-api-uo-getscriptname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getscriptname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetScriptName(0);
UO.Print("GetScriptName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptname-1-prima-chiamata-e-risultato-script-diretto"></a>
#### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- ScriptIndex=0 - il primo lancio corrente, che non necessariamente richiama lo script. SetScriptName modifica il nome visualizzato senza rinominare il file.
- string: nome visualizzato o "" se non è presente alcun indice. Un lancio esistente può anche avere il nome esplicitamente impostato su una stringa vuota.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

<a name="entry-api-uo-getscriptname-2-utilizzare-in-un-ciclo-o-in-una-condizione-funzione-dello-script"></a>
#### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- ScriptIndex=0 - il primo lancio corrente, che non necessariamente richiama lo script. SetScriptName modifica il nome visualizzato senza rinominare il file.
- string: nome visualizzato o "" se non è presente alcun indice. Un lancio esistente può anche avere il nome esplicitamente impostato su una stringa vuota.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

<a name="entry-api-uo-getscriptname-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- DescribeScript controlla lo stato e concatena il nome con il percorso. È possibile fare una pausa tra le chiamate; "mancante" è il valore della nostra funzione, non il risultato di GetScriptName.
- string: nome visualizzato o "" se non è presente alcun indice. Un lancio esistente può anche avere il nome esplicitamente impostato su una stringa vuota.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptname-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getscriptname-uogetscriptnamescriptindex--uogetscriptnameany"></a>
#### `UO.GetScriptName(scriptIndex)` — `UO.GetScriptName(Any)`

**Parametri:** `scriptIndex` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-1#helper-1e01ecd282c95acb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](IT-Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptpath"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptpath) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptpath) · [English](EN-UO-Commands-12#entry-api-uo-getscriptpath) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptpath) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptpath) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptpath) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptpath) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptpath) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptpath) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptpath)

<a name="entry-api-uo-getscriptpath-uogetscriptpath"></a>
## UO.GetScriptPath

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getscriptpath-firme-c"></a>
### Firme C

```csharp
string UO.GetScriptPath(object? scriptIndex);
```

Legge il percorso del file di origine di avvio attivo.

<a name="entry-api-uo-getscriptpath-parametri"></a>
### Parametri

- `scriptIndex` - Obbligatorio ScriptIndex - intero, indice da zero a fresco GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

<a name="entry-api-uo-getscriptpath-valore-restituito"></a>
### Valore restituito

string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.

<a name="entry-api-uo-getscriptpath-comportamento"></a>
### Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- ScriptIndex=0 seleziona la prima corsa corrente. Il risultato ne indica la fonte; il comando non apre, salva o esegue questo file.

<a name="entry-api-uo-getscriptpath-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getscriptpath-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetScriptPath(0);
UO.Print("GetScriptPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptpath-1-prima-chiamata-e-risultato-script-diretto"></a>
#### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- ScriptIndex=0 seleziona la prima corsa corrente. Il risultato ne indica la fonte; il comando non apre, salva o esegue questo file.
- string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptpath-2-utilizzare-in-un-ciclo-o-in-una-condizione-funzione-dello-script"></a>
#### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- ScriptIndex=0 seleziona la prima corsa corrente. Il risultato ne indica la fonte; il comando non apre, salva o esegue questo file.
- string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

<a name="entry-api-uo-getscriptpath-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- ReadScriptPath sostituisce il parametro fallback solo se il percorso è vuoto. Questa è una funzione separata e non un nuovo sovraccarico GetScriptPath.
- string: percorso salvato del file sorgente o "" se non è presente alcun indice. Quando si esegue il file, solitamente si tratta del percorso completo; Il comando o l'origine potrebbero non avere un file normale in memoria.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptpath-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getscriptpath-uogetscriptpathscriptindex--uogetscriptpathany"></a>
#### `UO.GetScriptPath(scriptIndex)` — `UO.GetScriptPath(Any)`

**Parametri:** `scriptIndex` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-21f819697225012f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](IT-Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptstate"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptstate) · [English](EN-UO-Commands-12#entry-api-uo-getscriptstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptstate) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptstate) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptstate) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptstate)

<a name="entry-api-uo-getscriptstate-uogetscriptstate"></a>
## UO.GetScriptState

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getscriptstate-firme-c"></a>
### Firme C

```csharp
int UO.GetScriptState(object? scriptIndex);
```

Legge lo stato di esecuzione per indice.

<a name="entry-api-uo-getscriptstate-parametri"></a>
### Parametri

- `scriptIndex` - Obbligatorio ScriptIndex - intero, indice da zero a fresco GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

<a name="entry-api-uo-getscriptstate-valore-restituito"></a>
### Valore restituito

int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.

<a name="entry-api-uo-getscriptstate-comportamento"></a>
### Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- Vengono prese in considerazione la pausa manuale/debug e la pausa di spegnimento configurata. Lo stato 1 non garantisce che lo script stia attualmente consumando CPU o ricevendo dati dal server.

<a name="entry-api-uo-getscriptstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getscriptstate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetScriptState(0);
UO.Print("GetScriptState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptstate-1-prima-chiamata-e-risultato-script-diretto"></a>
#### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Vengono prese in considerazione la pausa manuale/debug e la pausa di spegnimento configurata. Lo stato 1 non garantisce che lo script stia attualmente consumando CPU o ricevendo dati dal server.
- int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

<a name="entry-api-uo-getscriptstate-2-utilizzare-in-un-ciclo-o-in-una-condizione-funzione-dello-script"></a>
#### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Vengono prese in considerazione la pausa manuale/debug e la pausa di spegnimento configurata. Lo stato 1 non garantisce che lo script stia attualmente consumando CPU o ricevendo dati dal server.
- int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptstate-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- IsScriptActive converte 1 e 2 in true e 0 in false. GetScriptState stesso restituisce ancora un codice di stato numerico.
- int — codice di stato: 0 = no/sconosciuto, 1 = in esecuzione, 2 = pausa. Questo non è un bool: confronta esplicitamente con 1 o 2.
- Obbligatorio ScriptIndex è un numero intero, indice da zero dal nuovo GetScriptsList. Per un indice negativo o mancante, viene restituito il risultato vuoto/sconosciuto descritto. Non passare serial dell'oggetto, il nome della procedura, o ID del lancio da IDE.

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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptstate-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getscriptstate-uogetscriptstatescriptindex--uogetscriptstateany"></a>
#### `UO.GetScriptState(scriptIndex)` — `UO.GetScriptState(Any)`

**Parametri:** `scriptIndex` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-9499adacc04b2f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](IT-Runtime-Helpers-A#helper-ad680e5140d33730): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptscount"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptscount) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptscount) · [English](EN-UO-Commands-12#entry-api-uo-getscriptscount) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptscount) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptscount) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptscount) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptscount) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptscount) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptscount) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptscount)

<a name="entry-api-uo-getscriptscount-uogetscriptscount"></a>
## UO.GetScriptsCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getscriptscount-firme-c"></a>
### Firme C

```csharp
int UO.GetScriptsCount();
```

Conta le esecuzioni attive in questo client.

<a name="entry-api-uo-getscriptscount-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getscriptscount-valore-restituito"></a>
### Valore restituito

int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

<a name="entry-api-uo-getscriptscount-comportamento"></a>
### Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- Non ci sono argomenti. Il conteggio non ordina l'elenco e non modifica lo stato delle esecuzioni.

<a name="entry-api-uo-getscriptscount-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getscriptscount-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetScriptsCount();
UO.Print("GetScriptsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptscount-1-prima-chiamata-e-risultato-script-diretto"></a>
#### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Non ci sono argomenti. Il conteggio non ordina l'elenco e non modifica lo stato delle esecuzioni.
- int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

<a name="entry-api-uo-getscriptscount-2-utilizzare-in-un-ciclo-o-in-una-condizione-funzione-dello-script"></a>
#### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Non ci sono argomenti. Il conteggio non ordina l'elenco e non modifica lo stato delle esecuzioni.
- int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getscriptscount-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- HasOtherScripts confronta il conteggio con 1: lo script chiamante occupa tipicamente una voce. A differenza di GetScriptsCount, la funzione helper restituisce true/false.
- int >= 0: numero di esecuzioni attive, comprese quelle in pausa. Questa è una quantità, non un bool o un indice di script.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptscount-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getscriptscount-uogetscriptscount--uogetscriptscount"></a>
#### `UO.GetScriptsCount()` — `UO.GetScriptsCount()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-9de90986fa11e19a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](IT-Runtime-Helpers-D#helper-d51576b6e7175e89): `bridge.GetScriptsCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptslist"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptslist) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptslist) · [English](EN-UO-Commands-12#entry-api-uo-getscriptslist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptslist) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptslist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptslist) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptslist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptslist) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptslist) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptslist)

<a name="entry-api-uo-getscriptslist-uogetscriptslist"></a>
## UO.GetScriptsList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getscriptslist-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetScriptsList();
```

Restituisce gli indici degli script numerici correnti.

<a name="entry-api-uo-getscriptslist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getscriptslist-valore-restituito"></a>
### Valore restituito

Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

<a name="entry-api-uo-getscriptslist-comportamento"></a>
### Comportamento

- Vengono presi in considerazione i lanci in corso e quelli in pausa; sono esclusi quelli completati e che hanno ricevuto richiesta di cancellazione. Uno script in esecuzione solitamente tiene conto di se stesso. Il semplice caricamento della scheda IDE non è considerato un lancio.
- Gli indici sono le posizioni correnti nell'ordine di avvio. L'avvio/l'arresto degli script può spostare le posizioni. Chiamate diverse non formano un'istantanea atomica comune; rileggere l'elenco prima del successivo comando di controllo.
- GetScriptsList fornisce gli indici, GetScriptsCount la quantità, GetScriptState il codice dei tre stati. Non sostituire l'uno con l'altro né trattare qualsiasi risultato diverso da zero come il valore di true.
- Non ci sono argomenti. Passa ogni numero al corrispondente getter del nome, percorso o stato. L'array risultante è uno snapshot separato; modificarlo non controlla gli script.

<a name="entry-api-uo-getscriptslist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getscriptslist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetScriptsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getscriptslist-1-prima-chiamata-e-risultato-script-diretto"></a>
#### 1. Prima chiamata e risultato: script diretto

**Parametri e flusso di esecuzione:**

- Esegui lo script C# fornito. Il numero 0, dove viene passato, denota l'indice; le parentesi vuote non significano argomenti. Il testo Print è solo un messaggio di esempio.
- Non ci sono argomenti. Passa ogni numero al corrispondente getter del nome, percorso o stato. L'array risultante è uno snapshot separato; modificarlo non controlla gli script.
- Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

<a name="entry-api-uo-getscriptslist-2-utilizzare-in-un-ciclo-o-in-una-condizione-funzione-dello-script"></a>
#### 2. Utilizzare in un ciclo o in una condizione: funzione dello script

**Parametri e flusso di esecuzione:**

- This is a specific example of command sharing. Array indexing starts from zero; Please check the length before handling. UO.Wait(250), dove viene utilizzato, attende 250 millisecondi.
- Non ci sono argomenti. Passa ogni numero al corrispondente getter del nome, percorso o stato. L'array risultante è uno snapshot separato; modificarlo non controlla gli script.
- Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptslist-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Sotto Main c'è l'intera funzione. I suoi parametri e il risultato sono spiegati separatamente dal comando API che richiama.
- FindNamedScript scorre gli indici correnti e restituisce la prima corrispondenza esatta del nome visualizzato o -1. I nomi possono essere ripetuti, gli indici possono spostarsi in seguito.
- Array di int: indici 0..N-1 o un array vuoto. Gli elementi sono numeri, non nomi o voci di testo.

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptslist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getscriptslist-uogetscriptslist--uogetscriptslist"></a>
#### `UO.GetScriptsList()` — `UO.GetScriptsList()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-29d518509a5bdef2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](IT-Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getserial"></a>

[Українська](UO-Commands-16#entry-api-uo-getserial) · [Русский](RU-UO-Commands-16#entry-api-uo-getserial) · [English](EN-UO-Commands-12#entry-api-uo-getserial) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getserial) · [Français](FR-UO-Commands-13#entry-api-uo-getserial) · [Italiano](IT-UO-Commands-13#entry-api-uo-getserial) · [Español](ES-UO-Commands-13#entry-api-uo-getserial) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getserial) · [日本語](JA-UO-Commands-14#entry-api-uo-getserial) · [한국어](KO-UO-Commands-13#entry-api-uo-getserial)

<a name="entry-api-uo-getserial-uogetserial"></a>
## UO.GetSerial

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getserial-firme-c"></a>
### Firme C

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
```

Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa esadecimale.

<a name="entry-api-uo-getserial-parametri"></a>
### Parametri

- `id` - Stringa opzionale: alias standard, nome AddObject o testo numerico (decimale/esadecimale). Senza argomento, viene utilizzato serial del carattere corrente.

<a name="entry-api-uo-getserial-valore-restituito"></a>
### Valore restituito

string della forma "0x40001234" è un oggetto serial/ID univoco, otto cifre esadecimali dopo 0x. Il nome non risolto dà "0x00000000". Questo non è type. Il testo numerico viene formattato anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla Exists.

<a name="entry-api-uo-getserial-comportamento"></a>
### Comportamento

- I nomi degli alias vengono letti dallo stato corrente dello script/client. La stringa salvata serial non cambia automaticamente se l'alias punta successivamente a un oggetto diverso.

<a name="entry-api-uo-getserial-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getserial-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getserial-1-ottieni-id-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Ottieni ID del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono parametri, è selezionato self.
- serial – stringa esadecimale. Il valore 0x00000000 significa nessun carattere serial.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="entry-api-uo-getserial-2-utilizza-in-modo-sicuro-il-cognome-selezionato---funzione-script"></a>
#### 2. Utilizza in modo sicuro il cognome selezionato - Funzione script

**Parametri e flusso di esecuzione:**

- id="lasttarget" si risolve nell'ultimo bersaglio serial.
- Exists verifica la presenza dell'oggetto, GetName legge il suo nome noto al client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getserial-3-confronta-rappresentazioni-numeriche---classe-di-script"></a>
#### 3. Confronta rappresentazioni numeriche - Classe di script

**Parametri e flusso di esecuzione:**

- id è una stringa con decimale serial 1073746484.
- Il risultato 0x40001234 mostra la formattazione. Questo è un esempio di numero, non crea un oggetto e non ne garantisce l'esistenza.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getserial-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**Parametri:** Nessun parametro.

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](IT-Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="entry-api-uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**Parametri:** `id` (String)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](IT-Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsex"></a>

[Українська](UO-Commands-16#entry-api-uo-getsex) · [Русский](RU-UO-Commands-16#entry-api-uo-getsex) · [English](EN-UO-Commands-12#entry-api-uo-getsex) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getsex) · [Français](FR-UO-Commands-13#entry-api-uo-getsex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getsex) · [Español](ES-UO-Commands-13#entry-api-uo-getsex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsex) · [日本語](JA-UO-Commands-14#entry-api-uo-getsex) · [한국어](KO-UO-Commands-13#entry-api-uo-getsex)

<a name="entry-api-uo-getsex-uogetsex"></a>
## UO.GetSex

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getsex-firme-c"></a>
### Firme C

```csharp
int UO.GetSex();
```

Legge il sesso e il codice razziale dal modello client.

<a name="entry-api-uo-getsex-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getsex-valore-restituito"></a>
### Valore restituito

int - codice compatibile: 0=maschio umano, 1=femmina umana, 2=maschio elfo, 3=femmina elfo, 4=maschio gargoyle, 5=femmina gargoyle. Anche senza carattere è 0, quindi controlla la disponibilità di Exists(self). Questa non è una semplice femmina bool.

<a name="entry-api-uo-getsex-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getsex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getsex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getsex-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. Il sesso e il codice razziale vengono memorizzati nel valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(value));
```

<a name="entry-api-uo-getsex-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. Il sesso e il codice razza vengono utilizzati nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetSex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsex-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- Il cambiamento viene confrontato: genere e codice razziale. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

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
        var before = UO.GetSex();
        await Delay(1000);
        var after = UO.GetSex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getsex-uogetsex--uogetsex"></a>
#### `UO.GetSex()` — `UO.GetSex()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`](IT-Runtime-Helpers-9#helper-9df7e57821925d77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](IT-Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getshoplist"></a>

[Українська](UO-Commands-16#entry-api-uo-getshoplist) · [Русский](RU-UO-Commands-16#entry-api-uo-getshoplist) · [English](EN-UO-Commands-12#entry-api-uo-getshoplist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getshoplist) · [Français](FR-UO-Commands-14#entry-api-uo-getshoplist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getshoplist) · [Español](ES-UO-Commands-13#entry-api-uo-getshoplist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getshoplist) · [日本語](JA-UO-Commands-14#entry-api-uo-getshoplist) · [한국어](KO-UO-Commands-14#entry-api-uo-getshoplist)

<a name="entry-api-uo-getshoplist-uogetshoplist"></a>
## UO.GetShopList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getshoplist-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetShopList();
```

Legge i prodotti dell'ultima offerta attiva del venditore NPC. Ti consente di controllare il tipo, la quantità e il prezzo prima di acquistare o vendere.

<a name="entry-api-uo-getshoplist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getshoplist-valore-restituito"></a>
### Valore restituito

Array of string — array di stringhe, indici da 0. Ogni riga: serial|graphic|hue|importo|prezzo|nome. Seriale - ID posizione specifica, graphic - tipo, hue - colore; i primi tre campi sono scritti in formato 0x. Importo: unità disponibili meno la bozza nella finestra, prezzo: prezzo di una unità, nome: nome. Questo non è un elenco serial e nemmeno un elenco bool. Se non è presente alcuna offerta, l'array è vuoto. Il nome può contenere |: i primi cinque delimitatori definiscono i campi, il resto è il nome.

<a name="entry-api-uo-getshoplist-comportamento"></a>
### Comportamento

- Innanzitutto, come normale azione di gioco, apri un acquisto o una vendita dal NPC desiderato e attendi che il server offra. Queste squadre stesse non cercano un venditore, non aprono scambi, non stabiliscono un prezzo per un venditore personale e non trasferiscono oggetti tra i forzieri. Non viene passato come parametro il ID del venditore: in caso di più offerte viene utilizzata l'ultima.
- Nel manager l'offerta viene memorizzata nella sessione di gioco. Chiudendo il client grafico si salva la proposta e la bozza, aprendolo si ripristina la finestra. Chiudendo il negozio stesso, rispondendo, chiudendo il server o disconnettendo la connessione si rimuove l'offerta. Autobuy/autosell BadNewbie può elaborarlo prima dello script.
- La lettura non invia richieste al server. Questa è un'istantanea della fornitura già ricevuta, non una garanzia dello stock attuale di NPC. Il campo quantità riflette le unità, non il numero di righe/pile. ArrayLength(righe) conta le posizioni. I prezzi qui sono GetShopList; SendShopReply non accetta il prezzo.
- L'elenco esplicito sostituisce la bozza e non viene aggiunto ad essa. Ripetendo uno serial si somma la quantità; il totale è limitato dalla quantità totale dell'articolo nell'offerta. Sconosciuto serial, quantità errata o non positiva rifiuta l'intera risposta prima di inviarla, salvando l'offerta. Se non è presente alcuna frase, SendShopReply segnala un errore. La riga "0" non è un comando di annullamento; utilizzo "".

<a name="entry-api-uo-getshoplist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getshoplist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getshoplist-1-analizza-la-prima-posizione-script-diretto"></a>
#### 1. Analizza la prima posizione: script diretto

**Parametri e flusso di esecuzione:**

- GetWord utilizza l'indice di 0: 0 - serial, 1 - graphic, 2 - hue, 3 - quantità, 4 - prezzo. Prima di righe[0] viene controllata la lunghezza dell'array.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="entry-api-uo-getshoplist-2-acquista-fino-a-dieci-bende-ad-un-prezzo-limitato---funzione-script"></a>
#### 2. Acquista fino a dieci bende ad un prezzo limitato - funzione script

**Parametri e flusso di esecuzione:**

- Solo per l'offerta ACQUISTA pre-apertura. 0x0E21 — bende, 5 — prezzo unitario massimo, 10 — quantità richiesta. Viene assunta la prima posizione idonea; esatto serial viene letto dalla frase. Il codice non avvia l'acquisto stesso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="entry-api-uo-getshoplist-3-calcola-lo-stock-disponibile-del-tipo-selezionato---classe-di-scenario"></a>
#### 3. Calcola lo stock disponibile del tipo selezionato - classe di scenario

**Parametri e flusso di esecuzione:**

- La funzione ausiliaria è riportata per intero: somma il campo importo di tutte le posizioni del tipo specificato. Se la clausola è vuota, restituisce 0; questo è il numero di unità disponibili, non il numero di animali o oggetti sul personaggio.

<a name="entry-api-uo-getshoplist-elenchi-shop--elenchi-di-acquisto-e-vendita"></a>
### Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getshoplist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](IT-Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](IT-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillcap"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillcap) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillcap) · [English](EN-UO-Commands-12#entry-api-uo-getskillcap) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillcap) · [Français](FR-UO-Commands-14#entry-api-uo-getskillcap) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillcap) · [Español](ES-UO-Commands-13#entry-api-uo-getskillcap) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillcap) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillcap) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillcap)

<a name="entry-api-uo-getskillcap-uogetskillcap"></a>
## UO.GetSkillCap

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getskillcap-firme-c"></a>
### Firme C

```csharp
double UO.GetSkillCap(object? skillName);
```

Legge il limite di abilità ricevuto dal server.

<a name="entry-api-uo-getskillcap-parametri"></a>
### Parametri

- `skillName` - Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.

<a name="entry-api-uo-getskillcap-valore-restituito"></a>
### Valore restituito

double (Double) - punti abilità in incrementi di 0,1, ad esempio 95,1, non 951. Il campo CapFixed è diviso da 10 direttamente in Double. 0 significa abilità zero o nessun personaggio/abilità. Il risultato non è bool. Legacy SkillVal/BaseVal hanno una scala diversa: non mescolare queste famiglie.

<a name="entry-api-uo-getskillcap-comportamento"></a>
### Comportamento

- La lettura viene effettuata tramite Invoke sul thread di gioco in base ai dati già ricevuti; i pacchetti di rete non vengono inviati. L'abilità non viene utilizzata né allenata. Due richieste: due snapshot separati.
- Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="entry-api-uo-getskillcap-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getskillcap-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillcap-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillcap-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillcap-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

<a name="entry-api-uo-getskillcap-competenze"></a>
### Competenze

[Abilità](IT-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillcap-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getskillcap-uogetskillcapskillname--uogetskillcapany"></a>
#### `UO.GetSkillCap(skillName)` — `UO.GetSkillCap(Any)`

**Parametri:** `skillName` (Any)

**Risultato:** `double` / `Decimal`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-41bd3a14bc8cc243).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](IT-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillcurrentvalue"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillcurrentvalue) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillcurrentvalue) · [English](EN-UO-Commands-12#entry-api-uo-getskillcurrentvalue) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [Français](FR-UO-Commands-14#entry-api-uo-getskillcurrentvalue) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [Español](ES-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillcurrentvalue) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillcurrentvalue) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillcurrentvalue)

<a name="entry-api-uo-getskillcurrentvalue-uogetskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getskillcurrentvalue-firme-c"></a>
### Firme C

```csharp
double UO.GetSkillCurrentValue(object? skillName);
```

Legge il valore effettivo dell'abilità con i modificatori.

<a name="entry-api-uo-getskillcurrentvalue-parametri"></a>
### Parametri

- `skillName` - Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.

<a name="entry-api-uo-getskillcurrentvalue-valore-restituito"></a>
### Valore restituito

double (Double) - punti abilità in incrementi di 0,1, ad esempio 95,1, non 951. Il campo ValueFixed è diviso da 10 direttamente in Double. 0 significa abilità zero o nessun personaggio/abilità. Il risultato non è bool. Legacy SkillVal/BaseVal hanno una scala diversa: non mescolare queste famiglie.

<a name="entry-api-uo-getskillcurrentvalue-comportamento"></a>
### Comportamento

- La lettura viene effettuata tramite Invoke sul thread di gioco in base ai dati già ricevuti; i pacchetti di rete non vengono inviati. L'abilità non viene utilizzata né allenata. Due richieste: due snapshot separati.
- Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="entry-api-uo-getskillcurrentvalue-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getskillcurrentvalue-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillcurrentvalue-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillcurrentvalue-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillcurrentvalue-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

<a name="entry-api-uo-getskillcurrentvalue-competenze"></a>
### Competenze

[Abilità](IT-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillcurrentvalue-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getskillcurrentvalue-uogetskillcurrentvalueskillname--uogetskillcurrentvalueany"></a>
#### `UO.GetSkillCurrentValue(skillName)` — `UO.GetSkillCurrentValue(Any)`

**Parametri:** `skillName` (Any)

**Risultato:** `double` / `Decimal`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-1#helper-1cc8aa1bae70065b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](IT-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskilllockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getskilllockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getskilllockstate) · [English](EN-UO-Commands-12#entry-api-uo-getskilllockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskilllockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getskilllockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskilllockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskilllockstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getskilllockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getskilllockstate)

<a name="entry-api-uo-getskilllockstate-uogetskilllockstate"></a>
## UO.GetSkillLockState

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getskilllockstate-firme-c"></a>
### Firme C

```csharp
int UO.GetSkillLockState(object? skillName);
```

Legge la modalità di cambio abilità locale.

<a name="entry-api-uo-getskilllockstate-parametri"></a>
### Parametri

- `skillName` - Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.

<a name="entry-api-uo-getskilllockstate-valore-restituito"></a>
### Valore restituito

int: 0 - aumento, 1 - diminuzione, 2 - blocco. Questo è un codice di modalità, non true/false. Per un'abilità sconosciuta o un personaggio mancante, viene restituito −1.

<a name="entry-api-uo-getskilllockstate-comportamento"></a>
### Comportamento

- La lettura viene effettuata tramite Invoke sul thread di gioco in base ai dati già ricevuti; i pacchetti di rete non vengono inviati. L'abilità non viene utilizzata né allenata. Due richieste: due snapshot separati.
- Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="entry-api-uo-getskilllockstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getskilllockstate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskilllockstate-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getskilllockstate-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskilllockstate-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

<a name="entry-api-uo-getskilllockstate-competenze"></a>
### Competenze

[Abilità](IT-Skill-Catalog)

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskilllockstate-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getskilllockstate-uogetskilllockstateskillname--uogetskilllockstateany"></a>
#### `UO.GetSkillLockState(skillName)` — `UO.GetSkillLockState(Any)`

**Parametri:** `skillName` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e84fb89f2c16a4fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](IT-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillvalue"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillvalue) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillvalue) · [English](EN-UO-Commands-12#entry-api-uo-getskillvalue) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillvalue) · [Français](FR-UO-Commands-14#entry-api-uo-getskillvalue) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillvalue) · [Español](ES-UO-Commands-13#entry-api-uo-getskillvalue) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillvalue) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillvalue) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillvalue)

<a name="entry-api-uo-getskillvalue-uogetskillvalue"></a>
## UO.GetSkillValue

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getskillvalue-firme-c"></a>
### Firme C

```csharp
double UO.GetSkillValue(object? skillName);
```

Legge il valore base dell'abilità senza modificatori.

<a name="entry-api-uo-getskillvalue-parametri"></a>
### Parametri

- `skillName` - Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.

<a name="entry-api-uo-getskillvalue-valore-restituito"></a>
### Valore restituito

double (Double) - punti abilità in incrementi di 0,1, ad esempio 95,1, non 951. Il campo BaseFixed è diviso da 10 direttamente in Double. 0 significa abilità zero o nessun personaggio/abilità. Il risultato non è bool. Legacy SkillVal/BaseVal hanno una scala diversa: non mescolare queste famiglie.

<a name="entry-api-uo-getskillvalue-comportamento"></a>
### Comportamento

- La lettura viene effettuata tramite Invoke sul thread di gioco in base ai dati già ricevuti; i pacchetti di rete non vengono inviati. L'abilità non viene utilizzata né allenata. Due richieste: due snapshot separati.
- Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="entry-api-uo-getskillvalue-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getskillvalue-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillvalue-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillvalue-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillvalue-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

<a name="entry-api-uo-getskillvalue-competenze"></a>
### Competenze

[Abilità](IT-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillvalue-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getskillvalue-uogetskillvalueskillname--uogetskillvalueany"></a>
#### `UO.GetSkillValue(skillName)` — `UO.GetSkillValue(Any)`

**Parametri:** `skillName` (Any)

**Risultato:** `double` / `Decimal`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-587fbf94ab7ebb1c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](IT-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstam"></a>

[Українська](UO-Commands-16#entry-api-uo-getstam) · [Русский](RU-UO-Commands-16#entry-api-uo-getstam) · [English](EN-UO-Commands-12#entry-api-uo-getstam) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstam) · [Français](FR-UO-Commands-14#entry-api-uo-getstam) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstam) · [Español](ES-UO-Commands-13#entry-api-uo-getstam) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstam) · [日本語](JA-UO-Commands-14#entry-api-uo-getstam) · [한국어](KO-UO-Commands-14#entry-api-uo-getstam)

<a name="entry-api-uo-getstam-uogetstam"></a>
## UO.GetStam

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstam-firme-c"></a>
### Firme C

```csharp
int UO.GetStam();
dynamic UO.GetStam(object? objID);
```

Legge la resistenza attuale dal modello locale.

<a name="entry-api-uo-getstam-parametri"></a>
### Parametri

- `objID` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="entry-api-uo-getstam-valore-restituito"></a>
### Valore restituito

int è il valore del campo Stamina, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-getstam-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-getstam-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstam-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstam-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstam-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetStam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstam-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — oggetto precedentemente selezionato; Exists verifica la disponibilità. obj è l'unico parametro di ReadValue. La funzione restituisce il numero del comando invariato e viene fornito nella sua interezza.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstam-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstam-uogetstam--uogetstam"></a>
#### `UO.GetStam()` — `UO.GetStam()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStam]`](IT-Runtime-Helpers-1#helper-1e33f9c4cfea6f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstam-uogetstamobjid--uogetstamany"></a>
#### `UO.GetStam(objID)` — `UO.GetStam(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-fd4389d20cfb353e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`](IT-Runtime-Helpers-B#helper-bb0f8ec9e3c6066a): `bridge.GetStamina(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstam": return new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstamina"></a>

[Українська](UO-Commands-16#entry-api-uo-getstamina) · [Русский](RU-UO-Commands-16#entry-api-uo-getstamina) · [English](EN-UO-Commands-12#entry-api-uo-getstamina) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstamina) · [Français](FR-UO-Commands-14#entry-api-uo-getstamina) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstamina) · [Español](ES-UO-Commands-13#entry-api-uo-getstamina) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstamina) · [日本語](JA-UO-Commands-14#entry-api-uo-getstamina) · [한국어](KO-UO-Commands-14#entry-api-uo-getstamina)

<a name="entry-api-uo-getstamina-uogetstamina"></a>
## UO.GetStamina

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstamina-firme-c"></a>
### Firme C

```csharp
int UO.GetStamina();
```

Legge la resistenza attuale dal modello locale.

<a name="entry-api-uo-getstamina-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getstamina-valore-restituito"></a>
### Valore restituito

int è il valore del campo Stamina, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="entry-api-uo-getstamina-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="entry-api-uo-getstamina-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstamina-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstamina-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstamina-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetStamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstamina-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstamina-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstamina-uogetstamina--uogetstamina"></a>
#### `UO.GetStamina()` — `UO.GetStamina()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStamina]`](IT-Runtime-Helpers-6#helper-6620a19ea778dc7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatlockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatlockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatlockstate) · [English](EN-UO-Commands-12#entry-api-uo-getstatlockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatlockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getstatlockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatlockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getstatlockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatlockstate) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatlockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatlockstate)

<a name="entry-api-uo-getstatlockstate-uogetstatlockstate"></a>
## UO.GetStatLockState

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatlockstate-firme-c"></a>
### Firme C

```csharp
int UO.GetStatLockState(object? statNum);
```

Legge la modalità di modifica delle caratteristiche locali.

<a name="entry-api-uo-getstatlockstate-parametri"></a>
### Parametri

- `statNum` - Numero caratteristico obbligatorio: 0 - Converti.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.

<a name="entry-api-uo-getstatlockstate-valore-restituito"></a>
### Valore restituito

int: 0 - aumento, 1 - diminuzione, 2 - blocco. Questo è un codice di modalità, non true/false. Per un numero esterno a 0..2 restituisce −1. Se il carattere manca, per impostazione predefinita viene restituito un numero valido 0; questa non è una conferma dello stato del server.

<a name="entry-api-uo-getstatlockstate-comportamento"></a>
### Comportamento

- La lettura viene effettuata tramite Invoke sul thread di gioco in base ai dati già ricevuti; i pacchetti di rete non vengono inviati. L'abilità non viene utilizzata né allenata. Due richieste: due snapshot separati.
- Numero caratteristico obbligatorio: 0 - STR, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="entry-api-uo-getstatlockstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatlockstate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetStatLockState(0);
UO.Print("GetStatLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstatlockstate-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getstatlockstate-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatlockstate-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatlockstate-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatlockstate-uogetstatlockstatestatnum--uogetstatlockstateany"></a>
#### `UO.GetStatLockState(statNum)` — `UO.GetStatLockState(Any)`

**Parametri:** `statNum` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-413947896508f798).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](IT-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstaticart"></a>

[Українська](UO-Commands-16#entry-api-uo-getstaticart) · [Русский](RU-UO-Commands-16#entry-api-uo-getstaticart) · [English](EN-UO-Commands-13#entry-api-uo-getstaticart) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstaticart) · [Français](FR-UO-Commands-14#entry-api-uo-getstaticart) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstaticart) · [Español](ES-UO-Commands-13#entry-api-uo-getstaticart) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstaticart) · [日本語](JA-UO-Commands-15#entry-api-uo-getstaticart) · [한국어](KO-UO-Commands-14#entry-api-uo-getstaticart)

<a name="entry-api-uo-getstaticart-uogetstaticart"></a>
## UO.GetStaticArt

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstaticart-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetStaticArt(object? objType, object? hue);
```

Ottiene una singola immagine grafica dai file grafici di Ultima Online installati e la restituisce in memoria nel formato BMP. Utile per controllare le risorse di gioco, le dimensioni delle icone, leggere il colore dei pixel e confrontare le versioni colorate di un oggetto. Il comando in sé non apre una finestra, salva un file o cerca elementi nel mondo.

<a name="entry-api-uo-getstaticart-parametri"></a>
### Parametri

- `objType` — Grafico obbligatorio/type dalla sezione grafica statica: numero intero 0..65535, una stringa con quel numero o un nome memorizzato AddType. Ad esempio, 0x0EED è un'arte per una pila d'oro. Questo non è il serial dell'oggetto, le coordinate della mappa/riquadro o il numero dell'animazione del corpo. Per ottenere la grafica di un oggetto caricato, passa UO.GetType(item), dove oggetto è il suo serial. Quando il numero type è fuori intervallo, il risultato è un array vuoto; un nome di stringa sconosciuto provoca un errore di conversione.
- `hue` — Mandatory integer color value: 0 — original colors of the art; a positive value is hue from the client files. Numeric strings are acceptable, including the result UO.GetColor(item). The value is limited to the range 0..65535: negative becomes 0, too large becomes 65535. Qui -1 NON significa alcun colore. La grafica della bandiera PartialHue utilizza una colorazione parziale; per gli altri: completo. The result of a particular hue depends on the loaded color table.

<a name="entry-api-uo-getstaticart-valore-restituito"></a>
### Valore restituito

L'array è un array unidimensionale int, ogni elemento 0..255 rappresenta un byte del file BMP completo, a partire dall'intestazione. Indicizzazione con 0. Non è bool, non ID, non un percorso, non un oggetto bitmap e non una matrice di colori RGB. Un array vuoto significa che il numero type non è valido, manca la grafica o i file di gioco richiesti non sono caricati. Prima di leggere il titolo, controlla ArrayLength; l'array vuoto non è uguale al numero 0.

<a name="entry-api-uo-getstaticart-comportamento"></a>
### Comportamento

- Sono richiesti esattamente due argomenti. La lettura viene eseguita dalle risorse locali del client, senza richiesta al server. Non è richiesta l'esistenza di un oggetto nel mondo. Per mobile, un numero da GetType significa body; qui lo stesso numero indirizza una sezione di risorse diversa e non fornisce un'immagine dell'animazione del personaggio.
- Formato risultato: 24-bit BMP non compresso. Byte [0]=66 e [1]=77 - BM; [2..5] - dimensione dell'intero file; [10..13] - l'inizio dei pixel, ora 54; [14..17] - dimensione dell'intestazione DIB, ora 40; [18..21] - larghezza; [22..25] - altezza positiva; [26..27] - 1 aereo; [28..29] - 24 bit. I numeri multibyte sono scritti in little-endian.
- Ogni pixel occupa tre byte nell'ordine B, G, R. Le linee vanno dal basso verso l'alto e sono riempite con zero byte fino a un multiplo di 4. Lunghezza stringa = Int((larghezza * 3 + 3) / 4) * 4. Per le coordinate x,y dall'angolo in alto a sinistra, offset = 54 + (altezza - 1 - y) * passo + x * 3. Controllare i limiti e le dimensioni dell'array prima di accedere.
- La trasparenza della grafica originale non è preservata: BMP non contiene alfa qui. Lo sfondo trasparente diventa nero ed è impossibile distinguerlo dal pixel nero originale. Lo screenshot, il ridimensionamento della finestra di gioco, la luce, il raggio di visibilità e le coordinate degli oggetti non sono coinvolti.
- Per ogni chiamata viene generato un array di immagini. Se hai bisogno di grafica più volte, salva il risultato in una variabile ed elaboralo di nuovo. Non chiamare il caricamento/colorazione per ogni pixel all'interno del ciclo. Gli stessi parametri e i file invariati danno lo stesso risultato; non è necessario che diversi hue modifichino ogni pixel, specialmente con PartialHue.
- Un vero file .bmp necessita di un output binario dei byte esatti senza codifica del testo. Un file normale.WriteLine o JsonSave non crea BMP. Gli esempi seguenti elaborano l'array in memoria e non promettono la presenza di un File inesistente.WriteBytes.

<a name="entry-api-uo-getstaticart-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstaticart-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstaticart-1-controlla-la-dimensione-dellicona-prima-di-elaborarla-tu-stesso-script-diretto"></a>
#### 1. Controlla la dimensione dell'icona prima di elaborarla tu stesso: script diretto

**Parametri e flusso di esecuzione:**

- ObjType=0x0EED seleziona la risorsa, Tonalità=0 lascia i colori originali. L'array viene controllato prima di leggere gli offset 18 e 22. 64 è il limite dell'esempio, non un limite di comando.
- ArtSizeField è una funzione definita dall'utente C#, non un comando UO. Aggiunge quattro byte con i pesi 1, 256, 65536, 16777216. Lo script ti aiuta a scegliere la dimensione della tua cella; Non crea automaticamente un gump.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-2-calcola-rgb-di-un-pixel-tenendo-conto-delle-linee-invertite-bmp---funzione-script"></a>
#### 2. Calcola RGB di un pixel tenendo conto delle linee invertite BMP - funzione script

**Parametri e flusso di esecuzione:**

- GetStaticArt restituisce BMP; ArtPixelRGB è una funzione di esempio separata per questo formato. x=0,y=0 indica il pixel in alto a sinistra dell'immagine, non le coordinate mondiali. L'altezza sostitutiva-1-y è necessaria a causa dell'ordine delle linee dal basso verso l'alto.
- La funzione restituisce RGB int 0..16777215 e utilizza -1 solo come indicatore dell'assenza di un pixel. Il nero 0 è un colore valido, non false e non è un errore. Pertanto, il test per if rgb < 0 è separato da if rgb = 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-3-confronta-le-versioni-originali-e-colorate-della-stessa-lezione-di-grafica-e-sceneggiatura"></a>
#### 3. Confronta le versioni originali e colorate della stessa lezione di grafica e sceneggiatura

**Parametri e flusso di esecuzione:**

- 0x1F03 — Vesti grafiche; 0 e 0x0044 sono hue originali e selezionati. La stessa grafica dà le stesse dimensioni. Se il risultato è vuoto, il confronto non inizia.
- modificato conta diversi byte di canali di colore, non oggetti o numero di pixel. Un pixel può cambiare fino a tre byte. PartialHue, la tabella dei colori e i colori originali possono lasciare inalterata parte o tutta l'immagine; questa non è la prova di un errore di squadra.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstaticart-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstaticart-uogetstaticartobjtype-hue--uogetstaticartanyany"></a>
#### `UO.GetStaticArt(objType, hue)` — `UO.GetStaticArt(Any,Any)`

**Parametri:** `objType` (Any), `hue` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-bcd5ce84ba1f03d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](IT-Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictileat"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictileat) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictileat) · [English](EN-UO-Commands-13#entry-api-uo-getstatictileat) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictileat) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictileat) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictileat) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictileat) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictileat) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictileat) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictileat)

<a name="entry-api-uo-getstatictileat-uogetstatictileat"></a>
## UO.GetStaticTileAt

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatictileat-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetStaticTileAt(object? x, object? y, object? index);
dynamic UO.GetStaticTileAt(object? x, object? y, object? map, object? index);
```

Restituisce un record esteso di un record sopra il suolo della cella selezionata.

<a name="entry-api-uo-getstatictileat-parametri"></a>
### Parametri

- `x` — cella X della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `y` — cella Y della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.
- `index` — Il numero progressivo del record nei risultati GetStaticTiles, a partire da 0. Questo non è graphic, non Z e non è uno strato di equipaggiamento. Sotto forma di argomenti 3, l'indice viene al terzo posto; sotto forma di argomenti 4 terza mappa, indice quarto.

<a name="entry-api-uo-getstatictileat-valore-restituito"></a>
### Valore restituito

Matrice di campi 11 di un record; gli indici iniziano con 0:

- `[0] kind` — string: "terra", "statico" o "object".
- `[1] serial` - int: serial voce dinamica; per terra/statico è 0.
- `[2] graphic` - int: grafica type.
- `[3] x`, `[4] y` - int: coordinate mondiali della cella.
- `[5] z` - int: l'altezza della base nel mondo.
- `[6] hue` - int: colore, vicino al suolo 0.
- `[7] flags` - int: bit 32 bassi di flag di Tiledata.
- `[8] name` - string: nome da Tiledata.
- `[9] layer` - int: strato di attrezzature da Tiledata, vicino al suolo 0; non un indice statico.
- `[10] height` - int: altezza graphic dai dati piastrellati, vicino al suolo 0; non la coordinata Z.

Un array vuoto `[]` significa nessuna voce o una carta/cella inaccessibile. Per GetStaticTileAt, un indice negativo/troppo grande produce anche `[]`; L'overflow dell'indice non seleziona la voce di qualcun altro.

<a name="entry-api-uo-getstatictileat-comportamento"></a>
### Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controllare ArrayLength prima di leggere il campo. Z sta per altitudine mondiale; layer è la proprietà dell'attrezzatura da Tiledata e indice è il numero di serie della voce della cella.

<a name="entry-api-uo-getstatictileat-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatictileat-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictileat-1-leggi-type-z-e-sovrapponi-separatamente---script-diretto"></a>
#### 1. Leggi type, Z e sovrapponi separatamente - script diretto

**Parametri e flusso di esecuzione:**

- x/y: posizione del carattere; la carta viene abbassata e selezionata automaticamente. Per GetStaticTileAt indice=0 indica la prima voce.
- I campi [2], [5], [9] hanno significati diversi; tutti vengono letti solo dopo aver controllato la lunghezza di 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-2-ottieni-nome-e-altezza-graphic---funzione-script"></a>
#### 2. Ottieni nome e altezza graphic - funzione script

**Parametri e flusso di esecuzione:**

- Vengono utilizzate le stesse coordinate; GetStaticTileAt legge indice=0.
- piastrella[8] è la stringa del titolo, piastrella[10] è la dimensione dell'altezza da Tiledata, non la base Z.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-3-preparare-il-bersaglio-tramite-type-e-coordinate---classe-scenario"></a>
#### 3. Preparare il bersaglio tramite type e coordinate - classe scenario

**Parametri e flusso di esecuzione:**

- WaitTargetTile riceve graphic, x, y, z dai campi 2…5.
- Questa è solo la preparazione per il prossimo obiettivo. L'esempio non attiva uno strumento o un incantesimo. serial=0 per i dati statici non deve essere passato come ID dell'elemento.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictileat-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-index--uogetstatictileatanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, index)` — `UO.GetStaticTileAt(Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `index` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](IT-Runtime-Helpers-1#helper-152c28cc9470f65f).
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](IT-Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-map-index--uogetstatictileatanyanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, map, index)` — `UO.GetStaticTileAt(Any,Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `map` (Any), `index` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](IT-Runtime-Helpers-4#helper-46d993294172dfa2).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](IT-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](IT-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiledata"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiledata) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiledata) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiledata) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictiledata) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiledata) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiledata) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiledata) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiledata) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiledata)

<a name="entry-api-uo-getstatictiledata-uogetstatictiledata"></a>
## UO.GetStaticTileData

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatictiledata-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetStaticTileData(object? tile);
```

Legge la voce di riferimento esteso statico graphic da Tiledata.

<a name="entry-api-uo-getstatictiledata-parametri"></a>
### Parametri

- `tile` è una voce Grafica/type, non serial e non un indice all'interno di una cella. La tabella statica viene selezionata dal nome del comando stesso.

<a name="entry-api-uo-getstatictiledata-valore-restituito"></a>
### Valore restituito

Matrice di campi 17 per graphic validi. Tutti i campi int tranne il nome (string):

- `[0] graphic` — Registrazioni graphic/type.
- `[1] flags` - bit flag 32 di ordine basso.
- `[2] name` - nome da Tiledata (string).
- `[3] weight` — peso dai dati delle piastrelle.
- `[4] layer`: numero del livello dell'apparecchiatura.
- `[5] count` è il campo Count di Tiledata, non il numero di elementi nel mondo.
- Animazioni `[6] animId` - ID.
- `[7] hue` — hue da Tiledata.
- `[8] lightIndex` — indice della sorgente luminosa.
- `[9] height` - altezza graphic, non altezza mondiale Z.
- `[10] wet` — 1 se installato bagnato, altrimenti 0.
- `[11] impassable` — 1 se impraticabile, altrimenti 0.
- `[12] surface` — 1 se di superficie, altrimenti 0.
- `[13] foliage` — 1 se fogliame, altrimenti 0.
- `[14] door` — 1 se porta, altrimenti 0.
- `[15] wall` — 1 se muro, altrimenti 0.
- `[16] container` — 1 se contenitore, altrimenti 0.

Per un graphic non valido non ci sono proprietà di riferimento: viene restituito un breve array `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le proprietà. Questo non è un record Pascal o un elenco di oggetti.

<a name="entry-api-uo-getstatictiledata-comportamento"></a>
### Comportamento

- Il comando legge Tiledata e non richiede un elemento con quello graphic nel mondo. I flag descrivono la risorsa; il risultato non sostituisce un controllo completo del percorso.

<a name="entry-api-uo-getstatictiledata-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatictiledata-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiledata-1-leggi-il-nome-della-voce---script-diretto"></a>
#### 1. Leggi il nome della voce - script diretto

**Parametri e flusso di esecuzione:**

- Tile è il numero graphic della tabella selezionata.
- data[2] contiene il nome. Il controllo della lunghezza separa una voce completa da una voce breve di un graphic non valido.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-2-controlla-flag-booleano-individuale---funzione-script"></a>
#### 2. Controlla Flag booleano individuale - Funzione script

**Parametri e flusso di esecuzione:**

- data[11] è un campo invalicabile separato: 1 (condizione soddisfatta), 0 (condizione non soddisfatta).
- Questo controllo non tiene conto degli altri oggetti nella cella o delle abilità del personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-3-stampa-graphic-e-la-maschera-di-flag-generale---classe-di-script"></a>
#### 3. Stampa graphic e la maschera di flag generale - classe di script

**Parametri e flusso di esecuzione:**

- data[0] ripete il graphic trasmesso, data[1] è una maschera di flag generale.
- La maschera può contenere più bit contemporaneamente; il suo valore numerico non è serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiledata-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatictiledata-uogetstatictiledatatile--uogetstatictiledataany"></a>
#### `UO.GetStaticTileData(tile)` — `UO.GetStaticTileData(Any)`

**Parametri:** `tile` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-ab74fdfd527bab1a).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](IT-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiles"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiles) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiles) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiles) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictiles) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiles) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiles) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiles) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiles) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiles)

<a name="entry-api-uo-getstatictiles-uogetstatictiles"></a>
## UO.GetStaticTiles

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatictiles-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

Legge le voci sopra il suolo in una cella della mappa corrente.

<a name="entry-api-uo-getstatictiles-parametri"></a>
### Parametri

- `x` — cella X della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `y` — cella Y della mappa attualmente caricata; coordinate del mondo, non posizione all'interno del gump.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.

<a name="entry-api-uo-getstatictiles-valore-restituito"></a>
### Valore restituito

L'array è una sequenza piatta di int-triple `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Il numero di voci è uguale alla lunghezza dell'array / 3. Per la notazione i, graphic è in `[i*3]`, Z è in `[i*3+1]`, hue è in `[i*3+2]`. Un array vuoto significa nessuna voce o una scheda/cella inaccessibile. Il numero di serie e di livello non vengono restituiti qui.

<a name="entry-api-uo-getstatictiles-comportamento"></a>
### Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controllare ArrayLength prima di leggere il campo. Z sta per altitudine mondiale; layer è la proprietà dell'attrezzatura da Tiledata e indice è il numero di serie della voce della cella.
- Il bridge corrente elenca gli elementi statici, multipli e mondiali nella catena di celle. Il nome del comando non limita il risultato esclusivamente alle voci statics.mul. L'ordine della catena non garantisce l'ordinamento Z.

<a name="entry-api-uo-getstatictiles-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatictiles-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiles-1-contare-i-record-delle-celle-script-diretto"></a>
#### 1. Contare i record delle celle: script diretto

**Parametri e flusso di esecuzione:**

- x/y/map seleziona la cella corrente.
- La lunghezza dell'array è il numero di campi. Dividendo per 3 si ottiene il numero di voci.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictiles-2-passa-attraverso-graphic-e-laltezza-di-tutte-le-voci---funzione-script"></a>
#### 2. Passa attraverso graphic e l'altezza di tutte le voci - funzione script

**Parametri e flusso di esecuzione:**

- offset è l'indice del primo campo della tripla successiva, aumentato di 3.
- Il controllo offset+2 protegge l'intero record dalla lettura.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiles-3-leggi-hue-della-prima-voce---classe-script"></a>
#### 3. Leggi hue della prima voce - classe script

**Parametri e flusso di esecuzione:**

- x+1 seleziona una cella adiacente.
- piastrelle[2] — colore della prima voce; Questa non è la terza tessera.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiles-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `map` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](IT-Runtime-Helpers-0#helper-0c0c22656f1f763f).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](IT-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](IT-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatictilesarray-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.

<a name="entry-api-uo-getstatictilesarray-parametri"></a>
### Parametri

- `xmin` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `ymin` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `xmax` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `ymax` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `worldNum` — Mappa/sfaccettatura 0..255; utilizzare UO.WorldNum(). Un'altra mappa fornisce un Array vuoto. Se la mappa cambia tra i blocchi, il risultato parziale viene scartato.
- `tileType` - Una tessera graphic/type, solitamente 0..65535; questo non è serial. 0 è l'esatto graphic 0, -1 non significa alcun type. Un type non corrispondente dà un risultato vuoto.

<a name="entry-api-uo-getstatictilesarray-valore-restituito"></a>
### Valore restituito

Voci dell'array [graphic, X, Y, Z, hue]; tutti i campi int. graphic - type, Z - base, hue - colore. Più voci di cella rimangono separate. Nessuna corrispondenza: array vuoto. La quantità è ArrayLength(risultato), non il risultato stesso. Gli indici iniziano con 0. Questo non è un record bool, serial o Pascal; non esiste un settimo parametro di output.

<a name="entry-api-uo-getstatictilesarray-comportamento"></a>
### Comportamento

- Vengono letti i dati locali. La ricerca non cambia FindItem/FindCount e non esegue un comando di spostamento, bersaglio o di rete.
- Ordine: X ascendente, all'interno di X - Y ascendente. Le registrazioni di una cella preservano l'ordine del bridge; non è ordinato per distanza o altezza.
- La ricerca viene elaborata in blocchi fino a 32 celle con un budget flessibile di circa 1 ms. L'annullamento viene controllato tra una porzione e l'altra. Una cella complessa o una lettura a freddo potrebbero superare il budget. È meglio dividere una vasta area; il mondo può cambiare durante la lettura.
- Il ramo Statico del cliente corrente comprende Statico, Multi e Articolo dalla cella, compresi gli oggetti caricati a terra; Terreno e Mobile non sono inclusi. È più ampia della classica selezione di soli file statici.

<a name="entry-api-uo-getstatictilesarray-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatictilesarray-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1-cerca-vicino-a-un-personaggio---sceneggiatura-diretta"></a>
#### 1. Cerca vicino a un personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- x/y — posizione self, mappa — mappa corrente. La regione 3×3 comprende i confini. Nell'Es vengono trasmessi due type, nella forma normale uno. Modifica i campioni in base alle tue risorse; questo è un oggetto graphic, non un oggetto ID.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2-angoli-riorganizzati-e-output-di-tutti-i-campi---funzione-script"></a>
#### 2. Angoli riorganizzati e output di tutti i campi - funzione script

**Parametri e flusso di esecuzione:**

- La regione 2×2 viene trasferita dall'angolo maggiore a quello minore. L'algoritmo stesso normalizza i confini. riga: un record; PrintTile viene dichiarato nella sua interezza e formatta solo numeri, senza spostare nulla. graphic - type, x/y - coordinate, z - altezza, hue - colore. Per i terreni viene passato il condizionale hue=0: non vi è alcun campo colore nel record dei terreni.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3-nuovo-sondaggio-con-limite-di-tentativi---classe-script"></a>
#### 3. Nuovo sondaggio con limite di tentativi - Classe script

**Parametri e flusso di esecuzione:**

- Non più di tre ricerche per una cella; tra i tentativi WaitAsync(250). Ogni chiamata crea un nuovo risultato. La lunghezza zero significa che non ci sono corrispondenze ora, piuttosto che l'oggetto manca permanentemente dal server.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Parametri:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatictilesarrayex-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.

<a name="entry-api-uo-getstatictilesarrayex-parametri"></a>
### Parametri

- `xmin` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `ymin` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `xmax` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `ymax` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `worldNum` — Mappa/sfaccettatura 0..255; utilizzare UO.WorldNum(). Un'altra mappa fornisce un Array vuoto. Se la mappa cambia tra i blocchi, il risultato parziale viene scartato.
- `tileTypes` — Array di numerici graphic/type; ogni type corrispondente è acceso. La ripetizione di type non duplica le voci. Anche lo scalare viene preso come uno type. Array vuoto significa tutto type; un array di uno 0 cerca solo 0.

<a name="entry-api-uo-getstatictilesarrayex-valore-restituito"></a>
### Valore restituito

Voci dell'array [graphic, X, Y, Z, hue]; tutti i campi int. graphic - type, Z - base, hue - colore. Più voci di cella rimangono separate. Nessuna corrispondenza: array vuoto. La quantità è ArrayLength(risultato), non il risultato stesso. Gli indici iniziano con 0. Questo non è un record bool, serial o Pascal; non esiste un settimo parametro di output.

<a name="entry-api-uo-getstatictilesarrayex-comportamento"></a>
### Comportamento

- Vengono letti i dati locali. La ricerca non cambia FindItem/FindCount e non esegue un comando di spostamento, bersaglio o di rete.
- Ordine: X ascendente, all'interno di X - Y ascendente. Le registrazioni di una cella preservano l'ordine del bridge; non è ordinato per distanza o altezza.
- La ricerca viene elaborata in blocchi fino a 32 celle con un budget flessibile di circa 1 ms. L'annullamento viene controllato tra una porzione e l'altra. Una cella complessa o una lettura a freddo potrebbero superare il budget. È meglio dividere una vasta area; il mondo può cambiare durante la lettura.
- Il ramo Statico del cliente corrente comprende Statico, Multi e Articolo dalla cella, compresi gli oggetti caricati a terra; Terreno e Mobile non sono inclusi. È più ampia della classica selezione di soli file statici.

<a name="entry-api-uo-getstatictilesarrayex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatictilesarrayex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1-cerca-vicino-a-un-personaggio---sceneggiatura-diretta"></a>
#### 1. Cerca vicino a un personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- x/y — posizione self, mappa — mappa corrente. La regione 3×3 comprende i confini. Nell'Es vengono trasmessi due type, nella forma normale uno. Modifica i campioni in base alle tue risorse; questo è un oggetto graphic, non un oggetto ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2-angoli-riorganizzati-e-output-di-tutti-i-campi---funzione-script"></a>
#### 2. Angoli riorganizzati e output di tutti i campi - funzione script

**Parametri e flusso di esecuzione:**

- La regione 2×2 viene trasferita dall'angolo maggiore a quello minore. L'algoritmo stesso normalizza i confini. riga: un record; PrintTile viene dichiarato nella sua interezza e formatta solo numeri, senza spostare nulla. graphic - type, x/y - coordinate, z - altezza, hue - colore. Per i terreni viene passato il condizionale hue=0: non vi è alcun campo colore nel record dei terreni.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3-nuovo-sondaggio-con-limite-di-tentativi---classe-script"></a>
#### 3. Nuovo sondaggio con limite di tentativi - Classe script

**Parametri e flusso di esecuzione:**

- Non più di tre ricerche per una cella; tra i tentativi WaitAsync(250). Ogni chiamata crea un nuovo risultato. La lunghezza zero significa che non ci sono corrispondenze ora, piuttosto che l'oggetto manca permanentemente dal server.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Parametri:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getstatus-firme-c"></a>
### Firme C

```csharp
void UO.GetStatus(object? id);
```

Invia una richiesta al server per lo stato del mobile specificato.

<a name="entry-api-uo-getstatus-parametri"></a>
### Parametri

- `id` — Numero seriale dell'oggetto o nome supportato di self/backpack/lasttarget/oggetto salvato; le stringhe numeriche e le stringhe 0x vengono risolte dal runtime.

<a name="entry-api-uo-getstatus-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-getstatus-comportamento"></a>
### Comportamento

- string-form resolves name via GetObject; The int-form renders serial directly. Il bridge chiama GameActions.RequestMobileStatus(world,serial,true). Il comando non restituisce dati e non attende una risposta. Leggi GetHP/GetMaxHP e altri getter separatamente dopo l'aggiornamento mondiale.

<a name="entry-api-uo-getstatus-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getstatus-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1-richiesta-dello-stato-di-sé---script-diretto"></a>
#### 1. Richiesta dello stato di sé - script diretto

**Parametri e flusso di esecuzione:**

- Una richiesta di stato viene inviata senza attendere una risposta.

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-interroga-con-serial---funzione-script"></a>
#### 2. Interroga con serial - funzione script

**Parametri e flusso di esecuzione:**

- Il modulo int invia la stessa richiesta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3-lettura-dopo-una-pausa---lezione-di-sceneggiatura"></a>
#### 3. Lettura dopo una pausa - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Una pausa non garantisce una nuova risposta; i getter restituiscono il modello locale corrente.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**Parametri:** `id` (Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](IT-Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](IT-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**Parametri:** `id` (Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](IT-Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](IT-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


