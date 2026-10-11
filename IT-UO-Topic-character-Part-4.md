[Українська](UO-Topic-character-Part-4) · [Русский](RU-UO-Topic-character-Part-4) · [English](EN-UO-Topic-character-Part-4) · [Deutsch](DE-UO-Topic-character-Part-4) · [Français](FR-UO-Topic-character-Part-4) · [Italiano](IT-UO-Topic-character-Part-4) · [Español](ES-UO-Topic-character-Part-4) · [繁體中文](ZH-TW-UO-Topic-character-Part-4) · [日本語](JA-UO-Topic-character-Part-4) · [한국어](KO-UO-Topic-character-Part-4)

# Carattere — 4

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Parti del riferimento

[1](IT-UO-Topic-character) · [2](IT-UO-Topic-character-Part-2) · [3](IT-UO-Topic-character-Part-3) · [4](IT-UO-Topic-character-Part-4)

## Riferimento completo dei comandi

---

<a name="uo-resistpoison"></a>
## UO.ResistPoison

[Українська](UO-Topic-character-Part-4#uo-resistpoison) · [Русский](RU-UO-Topic-character-Part-4#uo-resistpoison) · [English](EN-UO-Topic-character-Part-4#uo-resistpoison) · [Deutsch](DE-UO-Topic-character-Part-4#uo-resistpoison) · [Français](FR-UO-Topic-character-Part-4#uo-resistpoison) · [Italiano](IT-UO-Topic-character-Part-4#uo-resistpoison) · [Español](ES-UO-Topic-character-Part-4#uo-resistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-resistpoison) · [日本語](JA-UO-Topic-character-Part-4#uo-resistpoison) · [한국어](KO-UO-Topic-character-Part-4#uo-resistpoison)

<a name="uo-resistpoison-firme-c"></a>
### Firme C#

```csharp
int UO.ResistPoison();
```

Legge il campo di resistenza del personaggio attuale: veleno.

<a name="uo-resistpoison-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resistpoison-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-resistpoison-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PoisonResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-resistpoison-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resistpoison-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ResistPoison();
UO.Print("ResistPoison: " + Convert.ToString(result));
```

<a name="uo-resistpoison-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-resistpoison-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPoison();
    await Delay(500);
    var after = UO.ResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistpoison-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

        var value = UO.ResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-self"></a>
## UO.Self

[Українська](UO-Topic-character-Part-4#uo-self) · [Русский](RU-UO-Topic-character-Part-4#uo-self) · [English](EN-UO-Topic-character-Part-4#uo-self) · [Deutsch](DE-UO-Topic-character-Part-4#uo-self) · [Français](FR-UO-Topic-character-Part-4#uo-self) · [Italiano](IT-UO-Topic-character-Part-4#uo-self) · [Español](ES-UO-Topic-character-Part-4#uo-self) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-self) · [日本語](JA-UO-Topic-character-Part-4#uo-self) · [한국어](KO-UO-Topic-character-Part-4#uo-self)

<a name="uo-self-firme-c"></a>
### Firme C#

```csharp
int UO.Self();
```

Restituisce ID del carattere corrente.

<a name="uo-self-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-self-valore-restituito"></a>
### Valore restituito

int - serial/ID, non graphic/type, livello, numero di elementi o bool. 0—non esiste alcun oggetto corrente. Tutti i bit 32 serial vengono salvati; controlla != 0, non == true o > 0. Il risultato salvato non viene aggiornato automaticamente. Legge World.Player.Serial; un giocatore scomparso o distrutto dà 0. La morte è diversa dall'allontanamento: il fantasma presente conserva il ID del personaggio.

<a name="uo-self-comportamento"></a>
### Comportamento

- Non ci sono parametri. Legge i dati locali tramite Invoke sullo streaming del gioco; l'annullamento dello script interrompe l'attesa per quel thread. Non invia il pacco, non apre il contenitore/destinazione e non trasferisce l'oggetto.
- Il self/backpack integrato senza parentesi viene letto di nuovo a meno che non venga sovrascritto da una variabile di script. I nomi delle stringhe vengono elaborati dal comando di ricezione. Nella destinazione del trasporto, "self" indica lo zaino e UO.Self() restituisce serial del personaggio. Per il contenitore ID, utilizzare UO.Backpack() esplicitamente.
- World.Clear rimuove il giocatore; le letture successive producono 0. Entrare nel mondo o cambiare la borsa equipaggiata può cambiare ID. Le letture individuali non sono atomiche. Un valore diverso da zero ID non dimostra la connessione, la risoluzione del server o il caricamento del contenuto.

<a name="uo-self-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-self-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Self();
UO.Print("Self: " + Convert.ToString(result));
```

<a name="uo-self-1-leggi-e-genera-id---script-diretto"></a>
#### 1. Leggi e genera ID - script diretto

**Parametri e flusso di esecuzione:**

- id memorizza il risultato di una chiamata; HEX formatta serial per il registro. L'esempio non seleziona né utilizza nulla.

```csharp
var id = UO.Self();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-self-2-rileva-modifica-id---funzione-script"></a>
#### 2. Rileva modifica ID - Funzione script

**Parametri e flusso di esecuzione:**

- prima/dopo vengono letti ad intervalli di 250 ms. UO.Wait aggiunto solo ad esempio. Uguaglianza significa finale identico ID; le modifiche intermedie potrebbero non essere perse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Self();
    await Delay(250);
    var after = UO.Self();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-self-3-funzione-completa-isownserial---classe-di-script"></a>
#### 3. Funzione completa IsOwnSerial - classe di script

**Parametri e flusso di esecuzione:**

- candidato - salvato ID LastTarget. IsOwnSerial(candidato) prende uno serial e restituisce bool: true per l'attuale proprio diverso da zero ID, altrimenti false. La definizione della funzione è riportata integralmente; l'obiettivo non cambia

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Self();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setarextparams"></a>
## UO.SetARExtParams

[Українська](UO-Topic-character-Part-4#uo-setarextparams) · [Русский](RU-UO-Topic-character-Part-4#uo-setarextparams) · [English](EN-UO-Topic-character-Part-4#uo-setarextparams) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setarextparams) · [Français](FR-UO-Topic-character-Part-4#uo-setarextparams) · [Italiano](IT-UO-Topic-character-Part-4#uo-setarextparams) · [Español](ES-UO-Topic-character-Part-4#uo-setarextparams) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setarextparams) · [日本語](JA-UO-Topic-character-Part-4#uo-setarextparams) · [한국어](KO-UO-Topic-character-Part-4#uo-setarextparams)

<a name="uo-setarextparams-firme-c"></a>
### Firme C#

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Specifica un server dall'elenco di frammenti e un carattere per l'accesso successivo. Utile quando lo script deve essere ricollegato da un certo personaggio dello stesso account.

<a name="uo-setarextparams-parametri"></a>
### Parametri

- `ShardName` — Nome visualizzato opzionale del server dall'elenco degli accessi, non IP o porta. Un valore vuoto o mancante viene assunto dall'attuale ShardName. Lo spazio bianco attorno ai bordi viene rimosso.
- `CharName` - Nome facoltativo di un carattere di account esistente. Un valore vuoto o mancante prende il nome self se noto. Questo è il nome, non il numero dello slot o serial; un nome non vuoto ha la precedenza sullo slot del profilo.
- `UseAtEveryConnect` - Flag opzionale: false/0 per impostazione predefinita - selezione una tantum; true/1 o altro numero intero diverso da zero: salva la selezione per accessi futuri in questa sessione.

<a name="uo-setarextparams-valore-restituito"></a>
### Valore restituito

void - nessun valore. Questo sta impostando l'input successivo, non confermando la connessione o l'esistenza del personaggio.

<a name="uo-setarextparams-comportamento"></a>
### Comportamento

- Nel gestore, i nonce vengono salvati durante i tentativi di rete falliti e vengono consumati solo dopo essere entrati nel mondo. Alla connessione successiva si ritorna alle impostazioni del profilo. Una scelta persistente dura fino al termine di una nuova impostazione o del proprietario della sessione; Il file del profilo del manager non viene sovrascritto. La nuova impostazione durante il login si applica al login successivo e non viene persa una volta completato quello corrente.
- In un client grafico separato, il server viene salvato come LastServerName, il carattere viene salvato come LastCharacterManager. Dopo aver effettuato con successo il login, il carattere diventa anche l'ultimo utilizzato: la disponibilità non implica il ritorno automatico al carattere precedente. L'override permanente risiede nel processo corrente.
- Il comando stesso non abilita la riconnessione automatica e non interrompe la connessione. A tale scopo, SetARStatus, Connect e Disconnect vengono utilizzati separatamente. I nomi devono essere presenti nelle liste dei server; il confronto non distingue tra maiuscole e minuscole. Se l'immissione automatica dei caratteri è disabilitata nel manager, rimane la selezione manuale. Il nome self potrebbe non essere conosciuto offline: specificare i nomi in modo esplicito. Il comando non modifica account, password, IP, porta e crittografia; valori vuoti senza nome corrente disponibile non cancellano la selezione precedentemente impostata.

<a name="uo-setarextparams-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setarextparams-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetARExtParams");
UO.SetARExtParams("", "", true);
```

<a name="uo-setarextparams-1-setarextparams---1---sceneggiatura-diretta"></a>
#### 1. SetARExtParams - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio funziona solo online. Le due righe vuote prendono i nomi attuali; true li salva per accessi ripetuti, SetARStatus(true) abilita la policy di riconnessione automatica. Non è prevista una riconnessione immediata.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setarextparams-2-setarextparams--2--funzione-di-script"></a>
#### 2. SetARExtParams — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Il secondo esempio seleziona Carattere di esempio solo se questo nome è nel vero GetCharsListForShard. L'array è indicizzato con 0; ToLowerInvariant confronta i nomi senza distinzione tra maiuscole e minuscole. false significa un input riuscito, dopo la configurazione, la riconnessione automatica è abilitata e viene chiamato Disconnect. Sostituisci il nome con il tuo. Se non è presente alcun nome, la connessione viene preservata. La pausa automatica potrebbe ritardare il ritorno fino al ripristino della connessione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setarextparams-3-setarextparams---3---classe-dello-scenario"></a>
#### 3. SetARExtParams - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio viene avviato da uno script offline in esecuzione. Il frammento di esempio e il carattere di esempio sono specificati esplicitamente; sostituirli con nomi reali. true preserva la selezione, false in SetARStatus disabilita i tentativi automatici, Connect richiede un input. Hai bisogno dei dettagli del tuo account salvato. Connect non aspetta che il mondo sia pronto; Uno script messo in pausa automaticamente non raggiungerà queste righe senza riprendere.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setarstatus"></a>
## UO.SetARStatus

[Українська](UO-Topic-character-Part-4#uo-setarstatus) · [Русский](RU-UO-Topic-character-Part-4#uo-setarstatus) · [English](EN-UO-Topic-character-Part-4#uo-setarstatus) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setarstatus) · [Français](FR-UO-Topic-character-Part-4#uo-setarstatus) · [Italiano](IT-UO-Topic-character-Part-4#uo-setarstatus) · [Español](ES-UO-Topic-character-Part-4#uo-setarstatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setarstatus) · [日本語](JA-UO-Topic-character-Part-4#uo-setarstatus) · [한국어](KO-UO-Topic-character-Part-4#uo-setarstatus)

<a name="uo-setarstatus-firme-c"></a>
### Firme C#

```csharp
void UO.SetARStatus(object? arg0);
```

Abilita o disabilita la riconnessione automatica.

<a name="uo-setarstatus-parametri"></a>
### Parametri

- `Value` - 0 si spegne; qualsiasi numero intero diverso da zero include.

<a name="uo-setarstatus-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setarstatus-comportamento"></a>
### Comportamento

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come abilitato != 0; Non è previsto il login/logout immediato al server.
- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

<a name="uo-setarstatus-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setarstatus-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetARStatus");
UO.SetARStatus(1);
```

<a name="uo-setarstatus-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Abilita o disabilita la riconnessione automatica.

```csharp
UO.SetARStatus(1);
```

<a name="uo-setarstatus-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come abilitato != 0; Non è previsto il login/logout immediato al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

<a name="uo-setarstatus-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```

---

<a name="uo-setarm"></a>
## UO.SetArm

[Українська](UO-Topic-character-Part-4#uo-setarm) · [Русский](RU-UO-Topic-character-Part-4#uo-setarm) · [English](EN-UO-Topic-character-Part-4#uo-setarm) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setarm) · [Français](FR-UO-Topic-character-Part-4#uo-setarm) · [Italiano](IT-UO-Topic-character-Part-4#uo-setarm) · [Español](ES-UO-Topic-character-Part-4#uo-setarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setarm) · [日本語](JA-UO-Topic-character-Part-4#uo-setarm) · [한국어](KO-UO-Topic-character-Part-4#uo-setarm)

<a name="uo-setarm-firme-c"></a>
### Firme C#

```csharp
void UO.SetArm(object? arg0);
```

Ricorda l'arma e lo scudo attuali in un set con nome.

<a name="uo-setarm-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-setarm-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-setarm-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setarm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setarm-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetArm");
UO.SetArm("battle");
```

<a name="uo-setarm-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- La foto è stata scattata adesso, quando le cose necessarie sono già state indossate. La sfida non equipaggia oggetti dallo zaino.

```csharp
UO.SetArm("battle");
```

<a name="uo-setarm-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Lo stesso nome viene utilizzato in diversi repository. SetDress() memorizza anche separatamente il set senza nome; non è una selezione di un nome precedentemente registrato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    return null;
}
```

<a name="uo-setarm-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- SaveIfReady controlla il livello di controllo: 3 - scarpe per vestiti, 1 - mano destra per armi. Se è vuoto, lo snapshot non verrà sovrascritto. Il 1/0 restituito appartiene all'helper, non a SetDress/SetArm.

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
        return SaveIfReady("battle");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(1, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetArm(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setdress"></a>
## UO.SetDress

[Українська](UO-Topic-character-Part-4#uo-setdress) · [Русский](RU-UO-Topic-character-Part-4#uo-setdress) · [English](EN-UO-Topic-character-Part-4#uo-setdress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setdress) · [Français](FR-UO-Topic-character-Part-4#uo-setdress) · [Italiano](IT-UO-Topic-character-Part-4#uo-setdress) · [Español](ES-UO-Topic-character-Part-4#uo-setdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setdress) · [日本語](JA-UO-Topic-character-Part-4#uo-setdress) · [한국어](KO-UO-Topic-character-Part-4#uo-setdress)

<a name="uo-setdress-firme-c"></a>
### Firme C#

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

Ricorda gli indumenti e le armature attualmente indossati per il successivo restauro.

<a name="uo-setdress-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-setdress-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-setdress-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setdress-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setdress-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetDress");
UO.SetDress();
```

<a name="uo-setdress-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- La foto è stata scattata adesso, quando le cose necessarie sono già state indossate. La sfida non equipaggia oggetti dallo zaino.

```csharp
UO.SetDress("travel");
```

<a name="uo-setdress-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Lo stesso nome viene utilizzato in diversi repository. SetDress() memorizza anche separatamente il set senza nome; non è una selezione di un nome precedentemente registrato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="uo-setdress-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- SaveIfReady controlla il livello di controllo: 3 - scarpe per vestiti, 1 - mano destra per armi. Se è vuoto, lo snapshot non verrà sovrascritto. Il 1/0 restituito appartiene all'helper, non a SetDress/SetArm.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setdressspeed"></a>
## UO.SetDressSpeed

[Українська](UO-Topic-character-Part-4#uo-setdressspeed) · [Русский](RU-UO-Topic-character-Part-4#uo-setdressspeed) · [English](EN-UO-Topic-character-Part-4#uo-setdressspeed) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setdressspeed) · [Français](FR-UO-Topic-character-Part-4#uo-setdressspeed) · [Italiano](IT-UO-Topic-character-Part-4#uo-setdressspeed) · [Español](ES-UO-Topic-character-Part-4#uo-setdressspeed) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setdressspeed) · [日本語](JA-UO-Topic-character-Part-4#uo-setdressspeed) · [한국어](KO-UO-Topic-character-Part-4#uo-setdressspeed)

<a name="uo-setdressspeed-firme-c"></a>
### Firme C#

```csharp
void UO.SetDressSpeed(object? arg0);
```

Imposta una pausa tra le richieste di cambio d'abito.

<a name="uo-setdressspeed-parametri"></a>
### Parametri

- `delayms` — int, millisecondi. Il valore è limitato a 10..10000 compreso.

<a name="uo-setdressspeed-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setdressspeed-comportamento"></a>
### Comportamento

- SetDressSpeed salva lo stato. DressSpeed = max(10, min(10000, ritardi)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.
- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setdressspeed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setdressspeed-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetDressSpeed");
UO.SetDressSpeed(250);
```

<a name="uo-setdressspeed-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Imposta una pausa tra le richieste di cambio d'abito.

```csharp
UO.SetDressSpeed(250);
```

<a name="uo-setdressspeed-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- SetDressSpeed salva lo stato. DressSpeed = max(10, min(10000, ritardi)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="uo-setdressspeed-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

---

<a name="uo-setstatlockstate"></a>
## UO.SetStatLockState

[Українська](UO-Topic-character-Part-4#uo-setstatlockstate) · [Русский](RU-UO-Topic-character-Part-4#uo-setstatlockstate) · [English](EN-UO-Topic-character-Part-4#uo-setstatlockstate) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setstatlockstate) · [Français](FR-UO-Topic-character-Part-4#uo-setstatlockstate) · [Italiano](IT-UO-Topic-character-Part-4#uo-setstatlockstate) · [Español](ES-UO-Topic-character-Part-4#uo-setstatlockstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setstatlockstate) · [日本語](JA-UO-Topic-character-Part-4#uo-setstatlockstate) · [한국어](KO-UO-Topic-character-Part-4#uo-setstatlockstate)

<a name="uo-setstatlockstate-firme-c"></a>
### Firme C#

```csharp
void UO.SetStatLockState(object? arg0, object? arg1);
```

Richiede una modifica alla modalità caratteristica.

<a name="uo-setstatlockstate-parametri"></a>
### Parametri

- `statNum` - Numero caratteristico obbligatorio: 0 - Converti.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- `statState` — Modalità obbligatoria: 0 — aumento, 1 — diminuzione, 2 — blocco. Questi sono tre codici, non bool; true/false non sostituiscono i nomi di tutte le modalità.

<a name="uo-setstatlockstate-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere utilizzato come successo/fallimento o paragonato a true. La lettura successiva mostra il modello locale, non la conferma del server.

<a name="uo-setstatlockstate-comportamento"></a>
### Comportamento

- Una richiesta valida invia un pacchetto attraverso GameActions e cambia immediatamente la modalità locale. Il server può applicare le proprie restrizioni; Gli aumenti di abilità o statistiche non sono garantiti. Abilità sconosciuta, indice/modalità non validi e carattere mancante vengono ignorati senza pacchetto.
- Numero caratteristico obbligatorio: 0 - Convert.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="uo-setstatlockstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setstatlockstate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetStatLockState");
UO.SetStatLockState(0, 2);
```

<a name="uo-setstatlockstate-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="uo-setstatlockstate-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setstatlockstate-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setstatstate"></a>
## UO.SetStatState

[Українська](UO-Topic-character-Part-4#uo-setstatstate) · [Русский](RU-UO-Topic-character-Part-4#uo-setstatstate) · [English](EN-UO-Topic-character-Part-4#uo-setstatstate) · [Deutsch](DE-UO-Topic-character-Part-4#uo-setstatstate) · [Français](FR-UO-Topic-character-Part-4#uo-setstatstate) · [Italiano](IT-UO-Topic-character-Part-4#uo-setstatstate) · [Español](ES-UO-Topic-character-Part-4#uo-setstatstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-setstatstate) · [日本語](JA-UO-Topic-character-Part-4#uo-setstatstate) · [한국어](KO-UO-Topic-character-Part-4#uo-setstatstate)

<a name="uo-setstatstate-firme-c"></a>
### Firme C#

```csharp
void UO.SetStatState(object? arg0, object? arg1);
```

Richiede una modifica alla modalità caratteristica.

<a name="uo-setstatstate-parametri"></a>
### Parametri

- `statNum` - Numero caratteristico obbligatorio: 0 - Converti.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- `statState` — Modalità obbligatoria: 0 — aumento, 1 — diminuzione, 2 — blocco. Questi sono tre codici, non bool; true/false non sostituiscono i nomi di tutte le modalità.

<a name="uo-setstatstate-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere utilizzato come successo/fallimento o paragonato a true. La lettura successiva mostra il modello locale, non la conferma del server.

<a name="uo-setstatstate-comportamento"></a>
### Comportamento

- Una richiesta valida invia un pacchetto attraverso GameActions e cambia immediatamente la modalità locale. Il server può applicare le proprie restrizioni; Gli aumenti di abilità o statistiche non sono garantiti. Abilità sconosciuta, indice/modalità non validi e carattere mancante vengono ignorati senza pacchetto.
- Numero caratteristico obbligatorio: 0 - Convert.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="uo-setstatstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setstatstate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetStatState");
UO.SetStatState(0, 2);
```

<a name="uo-setstatstate-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="uo-setstatstate-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setstatstate-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-sex"></a>
## UO.Sex

[Українська](UO-Topic-character-Part-4#uo-sex) · [Русский](RU-UO-Topic-character-Part-4#uo-sex) · [English](EN-UO-Topic-character-Part-4#uo-sex) · [Deutsch](DE-UO-Topic-character-Part-4#uo-sex) · [Français](FR-UO-Topic-character-Part-4#uo-sex) · [Italiano](IT-UO-Topic-character-Part-4#uo-sex) · [Español](ES-UO-Topic-character-Part-4#uo-sex) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-sex) · [日本語](JA-UO-Topic-character-Part-4#uo-sex) · [한국어](KO-UO-Topic-character-Part-4#uo-sex)

<a name="uo-sex-firme-c"></a>
### Firme C#

```csharp
dynamic UO.Sex();
```

Legge il sesso e il codice razziale dal modello client.

<a name="uo-sex-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-sex-valore-restituito"></a>
### Valore restituito

int - codice compatibile: 0=maschio umano, 1=femmina umana, 2=maschio elfo, 3=femmina elfo, 4=maschio gargoyle, 5=femmina gargoyle. Anche senza carattere è 0, quindi controlla la disponibilità di Exists(self). Questa non è una semplice femmina bool.

<a name="uo-sex-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

<a name="uo-sex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-sex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.Sex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-sex-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. Il sesso e il codice razziale vengono memorizzati nel valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Sex();
UO.Print("Sex: " + Convert.ToString(value));
```

<a name="uo-sex-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. Il sesso e il codice razza vengono utilizzati nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Sex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sex-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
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
        var before = UO.Sex();
        await Delay(1000);
        var after = UO.Sex();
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

---

<a name="uo-stam"></a>
## UO.Stam

[Українська](UO-Topic-character-Part-4#uo-stam) · [Русский](RU-UO-Topic-character-Part-4#uo-stam) · [English](EN-UO-Topic-character-Part-4#uo-stam) · [Deutsch](DE-UO-Topic-character-Part-4#uo-stam) · [Français](FR-UO-Topic-character-Part-4#uo-stam) · [Italiano](IT-UO-Topic-character-Part-4#uo-stam) · [Español](ES-UO-Topic-character-Part-4#uo-stam) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-stam) · [日本語](JA-UO-Topic-character-Part-4#uo-stam) · [한국어](KO-UO-Topic-character-Part-4#uo-stam)

<a name="uo-stam-firme-c"></a>
### Firme C#

```csharp
dynamic UO.Stam();
```

Legge la resistenza attuale dal modello locale.

<a name="uo-stam-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-stam-valore-restituito"></a>
### Valore restituito

int è il valore del campo Stamina, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-stam-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-stam-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-stam-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.Stam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-stam-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.Stam();
UO.Print("Stam: " + Convert.ToString(value));
```

<a name="uo-stam-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Stam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stam-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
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
        return UO.Stam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-stamina"></a>
## UO.Stamina

[Українська](UO-Topic-character-Part-4#uo-stamina) · [Русский](RU-UO-Topic-character-Part-4#uo-stamina) · [English](EN-UO-Topic-character-Part-4#uo-stamina) · [Deutsch](DE-UO-Topic-character-Part-4#uo-stamina) · [Français](FR-UO-Topic-character-Part-4#uo-stamina) · [Italiano](IT-UO-Topic-character-Part-4#uo-stamina) · [Español](ES-UO-Topic-character-Part-4#uo-stamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-stamina) · [日本語](JA-UO-Topic-character-Part-4#uo-stamina) · [한국어](KO-UO-Topic-character-Part-4#uo-stamina)

<a name="uo-stamina-firme-c"></a>
### Firme C#

```csharp
int UO.Stamina();
```

Legge la resistenza attuale dal modello locale.

<a name="uo-stamina-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-stamina-valore-restituito"></a>
### Valore restituito

int è il valore del campo Stamina, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-stamina-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-stamina-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-stamina-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(result));
```

<a name="uo-stamina-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(value));
```

<a name="uo-stamina-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Stamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stamina-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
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
        return UO.Stamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-str"></a>
## UO.Str

[Українська](UO-Topic-character-Part-4#uo-str) · [Русский](RU-UO-Topic-character-Part-4#uo-str) · [English](EN-UO-Topic-character-Part-4#uo-str) · [Deutsch](DE-UO-Topic-character-Part-4#uo-str) · [Français](FR-UO-Topic-character-Part-4#uo-str) · [Italiano](IT-UO-Topic-character-Part-4#uo-str) · [Español](ES-UO-Topic-character-Part-4#uo-str) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-str) · [日本語](JA-UO-Topic-character-Part-4#uo-str) · [한국어](KO-UO-Topic-character-Part-4#uo-str)

<a name="uo-str-firme-c"></a>
### Firme C#

```csharp
int UO.Str();
```

Legge la potenza attuale (Strength, Convert.ToString) del carattere.

<a name="uo-str-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-str-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="uo-str-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Strength se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Nomi caratteristici equivalenti con UO. e senza di essa, non fa distinzione tra maiuscole e minuscole: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-str-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-str-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Str();
UO.Print("Str: " + Convert.ToString(result));
```

<a name="uo-str-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.Str();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-str-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Str();
    await Delay(1000);
    var after = UO.Str();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-str-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Str();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-strength"></a>
## UO.Strength

[Українська](UO-Topic-character-Part-4#uo-strength) · [Русский](RU-UO-Topic-character-Part-4#uo-strength) · [English](EN-UO-Topic-character-Part-4#uo-strength) · [Deutsch](DE-UO-Topic-character-Part-4#uo-strength) · [Français](FR-UO-Topic-character-Part-4#uo-strength) · [Italiano](IT-UO-Topic-character-Part-4#uo-strength) · [Español](ES-UO-Topic-character-Part-4#uo-strength) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-strength) · [日本語](JA-UO-Topic-character-Part-4#uo-strength) · [한국어](KO-UO-Topic-character-Part-4#uo-strength)

<a name="uo-strength-firme-c"></a>
### Firme C#

```csharp
int UO.Strength();
```

Legge la potenza attuale (Strength, Convert.ToString) del carattere.

<a name="uo-strength-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-strength-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="uo-strength-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Strength se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Nomi caratteristici equivalenti con UO. e senza di essa, non fa distinzione tra maiuscole e minuscole: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-strength-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-strength-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Strength();
UO.Print("Strength: " + Convert.ToString(result));
```

<a name="uo-strength-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-strength-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-strength-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksdead"></a>
## UO.TicksDead

[Українська](UO-Topic-character-Part-4#uo-ticksdead) · [Русский](RU-UO-Topic-character-Part-4#uo-ticksdead) · [English](EN-UO-Topic-character-Part-4#uo-ticksdead) · [Deutsch](DE-UO-Topic-character-Part-4#uo-ticksdead) · [Français](FR-UO-Topic-character-Part-4#uo-ticksdead) · [Italiano](IT-UO-Topic-character-Part-4#uo-ticksdead) · [Español](ES-UO-Topic-character-Part-4#uo-ticksdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-ticksdead) · [日本語](JA-UO-Topic-character-Part-4#uo-ticksdead) · [한국어](KO-UO-Topic-character-Part-4#uo-ticksdead)

<a name="uo-ticksdead-firme-c"></a>
### Firme C#

```csharp
int UO.TicksDead();
```

Legge o segnala una morte notata per la prima volta.

<a name="uo-ticksdead-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-ticksdead-valore-restituito"></a>
### Valore restituito

int — UO.Timer in decimi di secondo dall'inizio del runtime, inizialmente 0. Non il numero di morti e non la durata della morte.

<a name="uo-ticksdead-comportamento"></a>
### Comportamento

- Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.
- Questo è il segno della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo il valore di 0 può essere ripristinato.

<a name="uo-ticksdead-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-ticksdead-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TicksDead();
UO.Print("TicksDead: " + Convert.ToString(result));
```

<a name="uo-ticksdead-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge o segnala una morte notata per la prima volta.

```csharp
UO.Print(UO.TicksDead());
```

<a name="uo-ticksdead-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ticksdead-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Questo è il segno della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo il valore di 0 può essere ripristinato.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

---

<a name="uo-togglefly"></a>
## UO.ToggleFly

[Українська](UO-Topic-character-Part-4#uo-togglefly) · [Русский](RU-UO-Topic-character-Part-4#uo-togglefly) · [English](EN-UO-Topic-character-Part-4#uo-togglefly) · [Deutsch](DE-UO-Topic-character-Part-4#uo-togglefly) · [Français](FR-UO-Topic-character-Part-4#uo-togglefly) · [Italiano](IT-UO-Topic-character-Part-4#uo-togglefly) · [Español](ES-UO-Topic-character-Part-4#uo-togglefly) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-togglefly) · [日本語](JA-UO-Topic-character-Part-4#uo-togglefly) · [한국어](KO-UO-Topic-character-Part-4#uo-togglefly)

<a name="uo-togglefly-firme-c"></a>
### Firme C#

```csharp
void UO.ToggleFly();
```

Richiede di cambiare il volo del proprio Gargoyle: da terra a volo, da volo a terra. Questa è un'azione e UO.Flying() controlla solo lo stato. Il comando sarà utile prima di un percorso che richiede una determinata modalità.

<a name="uo-togglefly-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-togglefly-valore-restituito"></a>
### Valore restituito

void - nessun valore. Questa non è true/false o la conferma del server. Controllare il risultato effettivo tramite UO.Flying() dopo aver elaborato la risposta del server.

<a name="uo-togglefly-comportamento"></a>
### Comportamento

- L'unica forma è UO.ToggleFly(), senza ID, coordinate e parametro true/false. Si riferisce al tuo personaggio; il volo di un altro mobile non può essere modificato.
- Invia una richiesta 0xBF con un sottocomando 0x0032. La chiamata in sé non controlla la razza, la versione del protocollo, le autorizzazioni del server o la modalità corrente; sceglilo per il tuo Gargoyle su un server abilitato al volo.
- Il server potrebbe non funzionare e l'aggiornamento dello stato arriverà successivamente. Non chiamare ToggleFly in un ciclo di attesa: richiamare nuovamente potrebbe annullare il passaggio precedente. Invia una richiesta e leggi Flying fino al timeout.
- L'altitudine Z e il segno di volo sono dati diversi. UO.Flying() restituisce int 1/true o 0/false; false è possibile anche se non è presente alcun carattere o il vecchio protocollo.

<a name="uo-togglefly-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-togglefly-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ToggleFly");
UO.ToggleFly();
```

<a name="uo-togglefly-1-abilita-il-volo-se-necessario-e-controlla-il-risultato-script-diretto"></a>
#### 1. Abilita il volo se necessario e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-togglefly-2-richiedi-limbarco-solo-durante-il-volo---funzione-script"></a>
#### 2. Richiedi l'imbarco solo durante il volo - funzione script

**Parametri e flusso di esecuzione:**

- Fino a 40 attende 50 ms, solo una richiesta. Il controllo Connected impedisce che l'arresto venga accettato come atterraggio riuscito. Mettere in pausa lo script può aumentare il tempo effettivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-togglefly-3-comando-di-attivazionedisattivazione-manuale-per-tasto-di-scelta-rapida---classe-di-script"></a>
#### 3. Comando di attivazione/disattivazione manuale per tasto di scelta rapida - Classe di script

**Parametri e flusso di esecuzione:**

- Assegna Main a un tasto per una richiesta di commutazione. Questo non è EnsureFlight: premendo nuovamente durante l'atterraggio delle richieste di volo. Una ripetizione chiave o due script paralleli possono inviare più richieste; nessun limitatore è installato qui.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-undress"></a>
## UO.Undress

[Українська](UO-Topic-character-Part-4#uo-undress) · [Русский](RU-UO-Topic-character-Part-4#uo-undress) · [English](EN-UO-Topic-character-Part-4#uo-undress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-undress) · [Français](FR-UO-Topic-character-Part-4#uo-undress) · [Italiano](IT-UO-Topic-character-Part-4#uo-undress) · [Español](ES-UO-Topic-character-Part-4#uo-undress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-undress) · [日本語](JA-UO-Topic-character-Part-4#uo-undress) · [한국어](KO-UO-Topic-character-Part-4#uo-undress)

<a name="uo-undress-firme-c"></a>
### Firme C#

```csharp
int UO.Undress();
```

Rimuove vestiti e armature dagli strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Mani, capelli, barba, zaino, cavalcatura e sponda non sono interessati.

<a name="uo-undress-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-undress-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-undress-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- Per un array, 1 significa che tutte le operazioni elencate sono accettate; in caso di eventuale rifiuto viene restituito 0. Gli elementi rimanenti vengono ancora elaborati, non è previsto alcun rollback. Un array vuoto produce 1 senza alcuna azione. Disarm/Undress dà 1 anche quando i layer richiesti sono già vuoti; il fallimento parziale dà 0.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-undress-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-undress-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Undress();
UO.Print("Undress: " + Convert.ToString(result));
```

<a name="uo-undress-1-undress---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. Undress - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
return UO.Undress();
```

<a name="uo-undress-2-undress---due-elementi-e-salvato-id---funzione-script"></a>
#### 2. Undress - Due elementi e salvato ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-undress-3-undress---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. Undress - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unequip"></a>
## UO.Unequip

[Українська](UO-Topic-character-Part-4#uo-unequip) · [Русский](RU-UO-Topic-character-Part-4#uo-unequip) · [English](EN-UO-Topic-character-Part-4#uo-unequip) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unequip) · [Français](FR-UO-Topic-character-Part-4#uo-unequip) · [Italiano](IT-UO-Topic-character-Part-4#uo-unequip) · [Español](ES-UO-Topic-character-Part-4#uo-unequip) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unequip) · [日本語](JA-UO-Topic-character-Part-4#uo-unequip) · [한국어](KO-UO-Topic-character-Part-4#uo-unequip)

<a name="uo-unequip-firme-c"></a>
### Firme C#

```csharp
int UO.Unequip(object? arg0);
```

Rimuove il suo oggetto dallo strato specificato nel suo zaino.

<a name="uo-unequip-parametri"></a>
### Parametri

- `layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.
- `Layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.

<a name="uo-unequip-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-unequip-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-unequip-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-unequip-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Unequip(1);
UO.Print("Unequip: " + Convert.ToString(result));
```

<a name="uo-unequip-1-unequip---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. Unequip - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
return UO.Unequip(1);
```

<a name="uo-unequip-2-unequip---due-elementi-e-salvato-id---funzione-script"></a>
#### 2. Unequip - Due elementi e salvato ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequip-3-unequip---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. Unequip - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unequipitems"></a>
## UO.UnequipItems

[Українська](UO-Topic-character-Part-4#uo-unequipitems) · [Русский](RU-UO-Topic-character-Part-4#uo-unequipitems) · [English](EN-UO-Topic-character-Part-4#uo-unequipitems) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unequipitems) · [Français](FR-UO-Topic-character-Part-4#uo-unequipitems) · [Italiano](IT-UO-Topic-character-Part-4#uo-unequipitems) · [Español](ES-UO-Topic-character-Part-4#uo-unequipitems) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unequipitems) · [日本語](JA-UO-Topic-character-Part-4#uo-unequipitems) · [한국어](KO-UO-Topic-character-Part-4#uo-unequipitems)

<a name="uo-unequipitems-firme-c"></a>
### Firme C#

```csharp
dynamic UO.UnequipItems(object? arg0);
```

Ripone nello zaino gli oggetti personali elencati. ID dell'oggetto di qualcun altro non rimuove il tuo oggetto dallo stesso livello.

<a name="uo-unequipitems-parametri"></a>
### Parametri

- `Items` - Richiesto ID o array ID di elementi. Gli elementi dell'array sono numeri o stringhe esadecimali numeriche. Il singolo argomento accetta anche "lasttarget"/nome AddObject. Per un array, utilizzare la dichiarazione di variabile items[1] per due elementi agli indici 0 e 1. Vengono trasmesse cose, non numeri di livello e non type.

<a name="uo-unequipitems-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-unequipitems-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- Per un array, 1 significa che tutte le operazioni elencate sono accettate; in caso di eventuale rifiuto viene restituito 0. Gli elementi rimanenti vengono ancora elaborati, non è previsto alcun rollback. Un array vuoto produce 1 senza alcuna azione. Disarm/Undress dà 1 anche quando i layer richiesti sono già vuoti; il fallimento parziale dà 0.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-unequipitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-unequipitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.UnequipItems(UO.ObjAtLayerEx(1, "self"));
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-unequipitems-1-unequipitems---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. UnequipItems - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-2-unequipitems---due-elementi-e-salvati-id---funzione-script"></a>
#### 2. UnequipItems - Due elementi e salvati ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-3-unequipitems---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. UnequipItems - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unsetarm"></a>
## UO.UnsetArm

[Українська](UO-Topic-character-Part-4#uo-unsetarm) · [Русский](RU-UO-Topic-character-Part-4#uo-unsetarm) · [English](EN-UO-Topic-character-Part-4#uo-unsetarm) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unsetarm) · [Français](FR-UO-Topic-character-Part-4#uo-unsetarm) · [Italiano](IT-UO-Topic-character-Part-4#uo-unsetarm) · [Español](ES-UO-Topic-character-Part-4#uo-unsetarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unsetarm) · [日本語](JA-UO-Topic-character-Part-4#uo-unsetarm) · [한국어](KO-UO-Topic-character-Part-4#uo-unsetarm)

<a name="uo-unsetarm-firme-c"></a>
### Firme C#

```csharp
void UO.UnsetArm(object? arg0);
```

Rimuove una voce per un set di armi con nome senza disarmare il personaggio.

<a name="uo-unsetarm-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-unsetarm-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-unsetarm-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- La cancellazione ha effetto solo sulla voce del nome selezionato. Gli oggetti rimangono sul personaggio, altri nomi e altri tipi di set non vengono influenzati. È accettabile cancellare nuovamente una voce mancante. UnsetDress e UnsetArm hanno un nome obbligatorio.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-unsetarm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-unsetarm-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UnsetArm");
UO.UnsetArm("battle");
```

<a name="uo-unsetarm-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Viene eliminata solo la voce specificata. I vestiti/armi non possono essere rimossi.

```csharp
UO.UnsetArm("battle");
```

<a name="uo-unsetarm-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- I nomi viaggio e battaglia vengono cancellati separatamente. Viene mantenuto lo stesso nome di un diverso tipo di set.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="uo-unsetarm-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- CleanupSets è una procedura completamente dichiarata per ripulire due nomi propri. il prefisso genera nomi di voci, non percorsi di file.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

---

<a name="uo-unsetdress"></a>
## UO.UnsetDress

[Українська](UO-Topic-character-Part-4#uo-unsetdress) · [Русский](RU-UO-Topic-character-Part-4#uo-unsetdress) · [English](EN-UO-Topic-character-Part-4#uo-unsetdress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unsetdress) · [Français](FR-UO-Topic-character-Part-4#uo-unsetdress) · [Italiano](IT-UO-Topic-character-Part-4#uo-unsetdress) · [Español](ES-UO-Topic-character-Part-4#uo-unsetdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unsetdress) · [日本語](JA-UO-Topic-character-Part-4#uo-unsetdress) · [한국어](KO-UO-Topic-character-Part-4#uo-unsetdress)

<a name="uo-unsetdress-firme-c"></a>
### Firme C#

```csharp
void UO.UnsetDress(object? arg0);
```

Elimina una voce per un set di vestiti con nome senza rimuovere gli articoli.

<a name="uo-unsetdress-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-unsetdress-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-unsetdress-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- La cancellazione ha effetto solo sulla voce del nome selezionato. Gli oggetti rimangono sul personaggio, altri nomi e altri tipi di set non vengono influenzati. È accettabile cancellare nuovamente una voce mancante. UnsetDress e UnsetArm hanno un nome obbligatorio.
- [UO.SetDress](IT-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-unsetdress-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-unsetdress-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UnsetDress");
UO.UnsetDress("travel");
```

<a name="uo-unsetdress-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Viene eliminata solo la voce specificata. I vestiti/armi non possono essere rimossi.

```csharp
UO.UnsetDress("travel");
```

<a name="uo-unsetdress-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- I nomi viaggio e battaglia vengono cancellati separatamente. Viene mantenuto lo stesso nome di un diverso tipo di set.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="uo-unsetdress-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- CleanupSets è una procedura completamente dichiarata per ripulire due nomi propri. il prefisso genera nomi di voci, non percorsi di file.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

---

<a name="uo-useotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[Українська](UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [English](EN-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Français](FR-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Español](ES-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-4#uo-useotherpaperdollscroll)

<a name="uo-useotherpaperdollscroll-firme-c"></a>
### Firme C#

```csharp
void UO.UseOtherPaperdollScroll(object? arg0);
```

Utilizza il serial specificato tramite bridge.UseObject, solitamente aprendo la bambola di carta del personaggio.

<a name="uo-useotherpaperdollscroll-parametri"></a>
### Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-useotherpaperdollscroll-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-useotherpaperdollscroll-comportamento"></a>
### Comportamento

- ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura del paperdoll e non attende che si apra.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-useotherpaperdollscroll-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-useotherpaperdollscroll-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="uo-useotherpaperdollscroll-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Utilizza il serial specificato tramite bridge.UseObject, solitamente aprendo la bambola di carta del personaggio.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ObjID si riferisce al carattere, non al pulsante di scorrimento ID. La chiamata non legge la struttura del paperdoll e non attende che si apra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-3-funzione-di-supporto-completa-classe-di-script"></a>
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
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-useselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[Українська](UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [English](EN-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Français](FR-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Español](ES-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-4#uo-useselfpaperdollscroll)

<a name="uo-useselfpaperdollscroll-firme-c"></a>
### Firme C#

```csharp
void UO.UseSelfPaperdollScroll();
```

Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.

<a name="uo-useselfpaperdollscroll-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-useselfpaperdollscroll-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-useselfpaperdollscroll-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non è prevista alcuna lettura o clic separato dell'elemento paperdoll; questa è la normale richiesta UseObject per self.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-useselfpaperdollscroll-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-useselfpaperdollscroll-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="uo-useselfpaperdollscroll-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Utilizza il personaggio corrente, solitamente aprendo una bambola di carta.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="uo-useselfpaperdollscroll-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non è prevista alcuna lettura o clic separato dell'elemento paperdoll; questa è la normale richiesta UseObject per self.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useselfpaperdollscroll-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

---

<a name="uo-wearitem"></a>
## UO.WearItem

[Українська](UO-Topic-character-Part-4#uo-wearitem) · [Русский](RU-UO-Topic-character-Part-4#uo-wearitem) · [English](EN-UO-Topic-character-Part-4#uo-wearitem) · [Deutsch](DE-UO-Topic-character-Part-4#uo-wearitem) · [Français](FR-UO-Topic-character-Part-4#uo-wearitem) · [Italiano](IT-UO-Topic-character-Part-4#uo-wearitem) · [Español](ES-UO-Topic-character-Part-4#uo-wearitem) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-wearitem) · [日本語](JA-UO-Topic-character-Part-4#uo-wearitem) · [한국어](KO-UO-Topic-character-Part-4#uo-wearitem)

<a name="uo-wearitem-firme-c"></a>
### Firme C#

```csharp
dynamic UO.WearItem(object? arg0, object? arg1);
```

Equipaggia l'oggetto selezionato sul livello numerico del tuo personaggio.

<a name="uo-wearitem-parametri"></a>
### Parametri

- `layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.
- `Layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.
- `id` - ID dell'oggetto specifico caricato: numero intero, stringa esadecimale, "lasttarget" o nome AddObject. Questo non è type. Esempio con 0x0F5E cercare prima la spada di graphic e ottenerla con ID.
- `ObjID` - ID dell'oggetto specifico caricato: numero intero, stringa esadecimale, "lasttarget" o nome AddObject. Questo non è type. Esempio con 0x0F5E cercare prima la spada di graphic e ottenerla con ID.

<a name="uo-wearitem-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-wearitem-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- [UO.EquipItems](IT-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](IT-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](IT-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-wearitem-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-wearitem-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + Convert.ToString(UO.WearItem(1, item)));
```

<a name="uo-wearitem-1-wearitem---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. WearItem - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wearitem-2-wearitem---due-elementi-e-salvati-id---funzione-script"></a>
#### 2. WearItem - Due elementi e salvati ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wearitem-3-wearitem---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. WearItem - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.WearItem(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-weight"></a>
## UO.Weight

[Українська](UO-Topic-character-Part-4#uo-weight) · [Русский](RU-UO-Topic-character-Part-4#uo-weight) · [English](EN-UO-Topic-character-Part-4#uo-weight) · [Deutsch](DE-UO-Topic-character-Part-4#uo-weight) · [Français](FR-UO-Topic-character-Part-4#uo-weight) · [Italiano](IT-UO-Topic-character-Part-4#uo-weight) · [Español](ES-UO-Topic-character-Part-4#uo-weight) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-weight) · [日本語](JA-UO-Topic-character-Part-4#uo-weight) · [한국어](KO-UO-Topic-character-Part-4#uo-weight)

<a name="uo-weight-firme-c"></a>
### Firme C#

```csharp
int UO.Weight();
```

Legge il contatore dello stato del tuo personaggio: peso attuale in pietre.

<a name="uo-weight-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-weight-valore-restituito"></a>
### Valore restituito

int — peso attuale in pietre, 0..65535 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-weight-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Weight se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- Weight legge il peso totale riportato dal server in pietre. Il peso del corpo, dell'attrezzatura e delle borse incluse nell'importo è determinato dalle regole dello Shard. Il team non attraversa i contenitori, non somma il peso degli articoli o aggiorna i bagagli chiusi. Questa non è la proprietà Weight di un singolo articolo, né il numero di articoli.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-weight-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-weight-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Weight();
UO.Print("Weight: " + Convert.ToString(result));
```

<a name="uo-weight-1-visualizza-contatore-salvato---script-diretto"></a>
#### 1. Visualizza contatore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza una chiamata senza argomento al proprio carattere; Convert.ToString formatta il numero del log senza cambiarne il significato.

```csharp
var value = UO.Weight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="uo-weight-2-osserva-il-cambiamento---funzione-script"></a>
#### 2. Osserva il cambiamento - Funzione script

**Parametri e flusso di esecuzione:**

- UO.Wait(500) separa il prima e il dopo di 500 millisecondi. difference can be positive, zero or negative; Gli aggiornamenti temporanei e le modifiche ai personaggi potrebbero essere saltati. La pausa è un esempio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Weight();
    await Delay(500);
    var after = UO.Weight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-weight-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- CanCarry(extra) ottiene un peso extra in pietre; 10 è un esempio, non il numero di stack. Rifiuta extra negativo, nessun giocatore o massimo <= 0, legge il peso e il limite attuali, quindi restituisce bool: true o false con extra <= massimo - corrente. La sottrazione evita l'eccesso di corrente + extra. In caso di sovraccarico, il risultato è false anche per extra=0. Questa è una valutazione locale, non una risoluzione del server; le letture non sono atomiche e il peso zero potrebbe essere sconosciuto.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
