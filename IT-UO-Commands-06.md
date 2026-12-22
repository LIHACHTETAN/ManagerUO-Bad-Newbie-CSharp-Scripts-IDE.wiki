# Comandi UO 6

<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-emptycontainer-firme-c"></a>
### Firme C

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Trasferisce tutto il contenuto diretto di una cassa, una borsa o un cadavere nel contenitore specificato. Il primo parametro è sempre il ritardo in millisecondi. Se non viene specificata alcuna origine, viene visualizzato un ambito locale: selezionare il contenitore di origine. La destinazione predefinita è lo zaino del personaggio attuale.

<a name="entry-api-uo-emptycontainer-parametri"></a>
### Parametri

- `delay` — Primo parametro richiesto: ritardo tra i trasferimenti, in millisecondi. Ad esempio 350 - 0,35 secondi. Vengono utilizzati valori interi; quelli negativi si riducono a 0. GrabDelay non viene aggiunto separatamente a questo ritardo. L'ultima pausa viene salvata in modo che la riga successiva non superi l'ultima richiesta.
- `source` — Secondo parametro opzionale: serial del contenitore di origine, una stringa numerica/esadecimale o il nome dell'oggetto salvato. Sono supportati lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Se il parametro manca o è uguale a 0, appare un mirino. Seleziona un oggetto contenitore o un cadavere; Esc annulla l'azione.
- `destination` - Il terzo parametro opzionale è serial o il nome salvato del contenitore di destinazione. backpack/self/my seleziona lo zaino del personaggio. receiving/catchbag seleziona il contenitore SetCatchBag installato (o lo zaino se non installato). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se si risolvono in un contenitore accessibile. Un alias sconosciuto o non impostato genera un errore. Se il parametro non è specificato viene utilizzato lo zaino; l'impostazione del contenitore receiving non modifica questa scelta. La destinazione deve esistere ed essere diversa dall'origine. Ground/0 non è un contenitore di destinazione valido qui.

<a name="entry-api-uo-emptycontainer-valore-restituito"></a>
### Valore restituito

int: 1 se la sorgente non fosse vuota e si potesse inviare una richiesta di trasferimento per ciascuna voce diretta selezionata; 0 quando la sorgente è vuota, l'ambito è annullato, la destinazione non è corretta, timeout del download o errore di invio parziale/completo. Questo è il risultato delle richieste del client, non una garanzia di svuotamento confermato dal server.

<a name="entry-api-uo-emptycontainer-comportamento"></a>
### Comportamento

- Forme esatte: EmptyContainer(ritardo), EmptyContainer(ritardo, sorgente), EmptyContainer(ritardo, sorgente, destinazione). Nella chat di gioco con il prefisso standard: ,emptycontainer 350; dalla sceneggiatura: UO.EmptyContainer(350).
- Durante la mira, il comando attende la selezione, l'annullamento o l'arresto di emergenza. Il client continua ad aggiornare l'immagine e la rete. Esc non invia alcun riporto, non utilizza il vecchio oggetto e restituisce 0. Se un'altra vista sostituisce questa selezione, anche l'azione viene annullata.
- Se il contenuto non è stato ancora scaricato, il client apre il sorgente e attende fino a 3000 ms affinché il server risponda. Il contenuto nascosto al client non può essere trasferito senza ottenere i dati del server. Un forziere inaccessibile/troppo lontano o un ban da parte del server comporteranno un fallimento invece della selezione di un altro contenitore.
- Dopo aver ricevuto i dati, viene creato un elenco di elementi diretti. Ogni stack viene migrato nella sua interezza, con una richiesta di acquisizione e reimpostazione alla volta. La borsa allegata viene trasportata interamente; i suoi contenuti non vengono cercati separatamente. I nuovi elementi aggiunti in seguito non sono inclusi nell'elenco corrente.
- Prima di ogni richiesta viene ricontrollato che l'articolo sia ancora nel contenitore originale. Non è possibile nidificare un contenitore all'interno di se stesso o del proprio figlio. Se il cursore è occupato da un altro elemento, il comando non lo ripristina per tuo conto.
- Un contenitore di destinazione mancante non viene sostituito da uno zaino. Un risultato 1 non significa che il server ha accettato tutte le azioni: se necessario, controlla il contenuto dopo aver aggiornato il server. Un arresto di emergenza interrompe l'attesa; Le azioni già inviate non vengono annullate.
- Un nome memorizzato sconosciuto o un formato di argomento non valido provoca un errore API anziché un ritorno 0. Distinguerlo da un oggetto mancante serial valido: per questo l'operazione restituisce 0.

<a name="entry-api-uo-emptycontainer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-emptycontainer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1-seleziona-una-cassa-o-un-cadavere-con-una-vista-e-trasferiscilo-nello-zaino---sceneggiatura-diretta"></a>
#### 1. Seleziona una cassa o un cadavere con una vista e trasferiscilo nello zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- L'unico parametro delay=350 specifica l'intervallo 350 ms. manca la fonte, quindi appare il mirino.
- manca anche la destinazione: il contenuto va nello zaino del personaggio. Scegli il contenitore/cadavere stesso, non solo un oggetto al suo interno.
- inviato riceve 1 o 0. Il significato di 0 unisce cancellazione, vuoto e fallimento; Vedi anche la rivista per i dettagli.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2-da-un-famoso-baule-a-uno-zaino-senza-scopo---funzione-di-script"></a>
#### 2. Da un famoso baule a uno zaino senza scopo - funzione di script

**Parametri e flusso di esecuzione:**

- ritardo=350; la fonte è la serial reale del torace, sostituisci la ID approssimativa con la tua. La vista non appare.
- Il terzo parametro non è specificato, quindi destinazione=backpack. Tutti i tipi di articoli diretti e pile complete sono inclusi nel riporto.
- Print visualizza il risultato dell'invio da parte del client, non il numero di elementi o la conferma del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3-tra-due-contenitori-selezionati-classe-di-script"></a>
#### 3. Tra due contenitori selezionati: classe di script

**Parametri e flusso di esecuzione:**

- AddObject con un parametro richiede di selezionare un oggetto e ne salva il nome. Le due selezioni vengono effettuate in sequenza.
- U EmptyContainer delay=350; fonte=borsa_fonte; destinazione=bagagli_destinazione. Il terzo parametro specifica una borsa specifica anziché uno zaino.
- I nomi devono riferirsi a contenitori diversi. La AddObject cancellata rimuove il significato precedente del suo nome, quindi la vecchia borsa non viene utilizzata accidentalmente.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4-dallultimo-contenitore-aperto-a-un-determinato-baule-sceneggiatura-diretta"></a>
#### 4. Dall'ultimo contenitore aperto a un determinato baule: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ritardo=500 — intervallo di mezzo secondo. source=lastcontainer - l'ultimo contenitore aperto dal server in questo client.
- destinazione - esplicito ID del tuo petto; sostituire esempio. lastcontainer e lastobject hanno significati diversi: l'ultimo contenitore aperto e l'ultimo oggetto utilizzato.
- Prima di iniziare, assicurati che l'ultima fonte che hai aperto fosse quella che ti serve. Il carry non apre ricorsivamente i suoi bag annidati.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5-seleziona-una-fonte-a-vista-specifica-la-destinazione-in-anticipo---funzione-script"></a>
#### 5. Seleziona una fonte a vista, specifica la destinazione in anticipo - funzione script

**Parametri e flusso di esecuzione:**

- ritardo=350; source=0 chiama specificamente l'ambito, pur mantenendo la possibilità di passare un terzo parametro.
- destinazione=la memoria punta a un forziere salvato in precedenza. Una volta selezionata una fonte, il contenuto viene trasferito lì.
- Esc restituisce sent=0 senza andare a capo. Se l'archivio è sconosciuto o non esiste, un altro contenitore non viene selezionato automaticamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Parametri:** `delay` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](IT-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Parametri:** `delay` (Any), `source` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](IT-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Parametri:** `delay` (Any), `source` (Any), `destination` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](IT-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-energyresist-firme-c"></a>
### Firme C

```csharp
int UO.EnergyResist();
```

Legge il campo di resistenza del personaggio attuale: energia.

<a name="entry-api-uo-energyresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-energyresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-energyresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.EnergyResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-energyresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-energyresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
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

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](IT-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-equip-firme-c"></a>
### Firme C

```csharp
int UO.Equip(object? layer, object? id);
```

Equipaggia l'oggetto selezionato al livello specificato del tuo personaggio.

<a name="entry-api-uo-equip-parametri"></a>
### Parametri

- `layer` - Numero del livello, ad esempio 1 - mano destra, 2 - sinistra. Equip e Unequip accettano anche un nome di livello, come "Rhand". WearItem utilizza un livello numerico. Lo strato deve corrispondere allo strato indossabile dell'articolo; non è graphic e non ID.
- `id` - ID dell'oggetto specifico caricato: numero intero, stringa esadecimale, "lasttarget" o nome AddObject. Questo non è type. Esempio con 0x0F5E cercare prima la spada di graphic e ottenerla con ID.

<a name="entry-api-uo-equip-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-equip-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- [UO.EquipItems](IT-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](IT-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](IT-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](IT-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Commands-19#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-equip-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. Equip - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip---due-elementi-e-salvato-id---funzione-script"></a>
#### 2. Equip - Due elementi e salvato ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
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

<a name="entry-api-uo-equip-3-equip---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. Equip - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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

        if (!(Truth(UO.Equip(layer, item))))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equip-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Parametri:** `layer` (Any/String), `id` (Any/Integer/String)

**Risultato:** `int` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](IT-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Parametri:** `layer` (Any/String), `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](IT-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](IT-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Parametri:** `layer` (Any/String), `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-equipdressset-firme-c"></a>
### Firme C

```csharp
dynamic UO.EquipDressSet();
```

Nome alternativo DressSavedSet: ripristina lo stesso set di vestiti senza nome.

<a name="entry-api-uo-equipdressset-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-equipdressset-valore-restituito"></a>
### Valore restituito

Infatti, flag numerico int: 1 (condizione soddisfatta) - tutte le richieste necessarie sono accettate localmente o i livelli necessari sono già abbinati; 0 (condizione non soddisfatta) - nessuna composizione, nessuna connessione o almeno una richiesta è stata rifiutata. Registrazione object? lo consente int. Questo non è ID, il numero di articoli indossati o la conferma del server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-equipdressset-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- Una corrispondenza esatta tra il ID corrente e quello salvato viene saltata, senza essere utilizzata/rilanciata nuovamente. Un elemento mancante non viene sostituito da un type simile. Il fallimento di un'operazione non cancella quelle riuscite e non interferisce con i tentativi delle altre; Non esiste un rollback automatico. Hai bisogno di connessione e materiale caricato. Quando rimosso, viene utilizzato un vero zaino.
- UO.Set("equipfordress", 0) seleziona la richiesta di utilizzo dell'oggetto (modalità iniziale); valore diverso da zero: raccogli/equipaggia. Lo strato indossabile desiderato viene controllato in entrambe le modalità. Un capo già indossato non può essere cambiato con l'uso ripetuto. DressSpeed è valido dopo la richiesta accettata, il ritiro rispetta inoltre DropDelay.
- Dress e Arm restituiscono null anche in caso di guasto. Il messaggio che le richieste sono state accettate non significa conferma da parte del server. Per la continuazione dipendente dall'indossamento, controllare gli strati effettivi con aspettative limitate.
- [UO.SetDress](IT-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](IT-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](IT-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](IT-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](IT-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-equipdressset-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Il set richiesto deve essere salvato in precedenza nello stesso stato di runtime. Non chiamare SetDress/SetArm subito prima di ogni ripristino: questo sovrascriverà la destinazione con gli elementi correnti.

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Un equipfordress diverso da zero seleziona raccolta/equipaggiamento; 350 — millisecondi DressSpeed. Queste impostazioni rimangono in fase di esecuzione dopo l'esempio. La rimozione e l'indossamento vengono decisi dal server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — ID cose che dovrebbero essere incluse in un set precedentemente salvato. Lo strato di controllo 3 significa scarpe, 1 significa mano destra. AwaitSlot effettua controlli fino a 20 con una pausa di 100 ms e non ripete il comando. Ciò conferma solo l'elemento selezionato, non l'intero set.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipdressset-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-equipitems-firme-c"></a>
### Firme C

```csharp
dynamic UO.EquipItems(object? items);
```

Equipaggia un oggetto o una serie di oggetti. Lo strato di ogni articolo è determinato dai suoi dati indossabili, quindi l'articolo può essere indossato da uno zaino.

<a name="entry-api-uo-equipitems-parametri"></a>
### Parametri

- `items` - Richiesto ID o array ID di elementi. Gli elementi dell'array sono numeri o stringhe esadecimali numeriche. Il singolo argomento accetta anche "lasttarget"/nome AddObject. Per un array, utilizzare la dichiarazione di variabile items[1] per due elementi agli indici 0 e 1. Vengono trasmesse cose, non numeri di livello e non type.

<a name="entry-api-uo-equipitems-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-equipitems-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- Per un array, 1 significa che tutte le operazioni elencate sono accettate; in caso di eventuale rifiuto viene restituito 0. Gli elementi rimanenti vengono ancora elaborati, non è previsto alcun rollback. Un array vuoto produce 1 senza alcuna azione. Disarm/Undress dà 1 anche quando i layer richiesti sono già vuoti; il fallimento parziale dà 0.
- [UO.EquipItems](IT-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](IT-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](IT-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](IT-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Commands-19#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-equipitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. EquipItems - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems---due-elementi-e-salvati-id---funzione-script"></a>
#### 2. EquipItems - Due elementi e salvati ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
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

<a name="entry-api-uo-equipitems-3-equipitems---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. EquipItems - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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

        if (!(Truth(UO.EquipItems(item))))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipitems-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Parametri:** `items` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](IT-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-equiplastweapon-firme-c"></a>
### Firme C

```csharp
void UO.EquipLastWeapon();
```

Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.

<a name="entry-api-uo-equiplastweapon-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-equiplastweapon-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-equiplastweapon-comportamento"></a>
### Comportamento

- Bridge memorizza _lastRightHand e _lastLeftHand. Una destra diversa da zero serial viene trasmessa Equip(OneHanded), una sinistra diversa da zero - Equip(TwoHanded). Le voci vuote vengono saltate. Queste sono due possibili richieste, non un ripristino confermato atomicamente da parte del server.

<a name="entry-api-uo-equiplastweapon-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-equiplastweapon-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1-ripristina-arma---script-diretto"></a>
#### 1. Ripristina arma - script diretto

**Parametri e flusso di esecuzione:**

- Vengono utilizzate solo le mani del bridge serial salvate.

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2-se-cè-una-connessione---funzione-script"></a>
#### 2. Se c'è una connessione - funzione script

**Parametri e flusso di esecuzione:**

- Il test della connessione viene eseguito prima dell'invio delle richieste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3-procedura-di-ripristino---classe-di-script"></a>
#### 3. Procedura di ripristino - Classe di script

**Parametri e flusso di esecuzione:**

- Un aiutante completamente dichiarato provoca il ripristino di un set di mani.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](IT-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-equipt-firme-c"></a>
### Firme C

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-parametri"></a>
### Parametri

- `layer` — Livello attrezzatura. La linea "Rhand" è la mano destra (1), "Lhand" è la mano sinistra (2); è accettabile anche un numero numerico. Tutti i nomi riconosciuti sono elencati nella tabella dei livelli. La stringa "1" non sostituisce il numero 1: un nome di stringa sconosciuto causa un errore. Seleziona il livello attuale dell'oggetto stesso: il comando non cambia il suo slot valido.
- `type` - Un oggetto graphic, ad esempio 0x0F51 - un pugnale. Non è serial di una cosa particolare e non graphic di un corpo mobile. Un numero o una stringa esadecimale numerica. Il colore non è specificato: viene cercato qualsiasi hue; la ricerca include ricorsivamente i sottocontenitori caricati nello zaino. -1/0xFFFF poiché le ricerche con caratteri jolly qui sono praticamente inutili per la scelta delle armi: verrà presa la prima cosa che potrebbe non corrispondere al layer.

<a name="entry-api-uo-equipt-valore-restituito"></a>
### Valore restituito

void: questo modulo C# non restituisce un valore. Non assegnare la sua chiamata a una variabile e non usarla in if. Per verificare l'accettazione di una richiesta con due argomenti interi, utilizzare UO.Equipt. In entrambi i casi, controllare l'effettiva attrezzatura dopo che il server ha risposto tramite ObjAtLayer e GetType.

<a name="entry-api-uo-equipt-comportamento"></a>
### Comportamento

- Entrambi gli argomenti sono obbligatori. Prima FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; Non esiste una scelta separata per qualità, hue o nome.
- Il cliente controlla la bandiera indossabile, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se manca un articolo, il modulo void visualizza il messaggio Nessun articolo trovato; la forma numerica restituisce 0. Se devi selezionare un elemento specifico per colore/serial, utilizza FindType e Equip separati. [UO.Equip](IT-UO-Commands-06#entry-api-uo-equip) prende ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

<a name="entry-api-uo-equipt-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-equipt-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1-equipaggia-il-pugnale-in-base-al-nome-del-livello-di-stringa-script-diretto"></a>
#### 1. Equipaggia il pugnale in base al nome del livello di stringa: script diretto

**Parametri e flusso di esecuzione:**

- La linea Rhand seleziona il livello di destra. Il pugnale deve essere accessibile in uno zaino carico. Qualsiasi colore; il numero di argomenti è sempre due.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2-gestire-lerrore-del-modulo-numero-funzione-dello-script"></a>
#### 2. Gestire l'errore del modulo numero: funzione dello script

**Parametri e flusso di esecuzione:**

- 1 - livello, 0x0F51 - type. La stringa C# forma EquipT restituisce void; L'accettazione di una richiesta non può essere verificata dal suo esito. 300 ms - breve attesa ad esempio; l'assenza di qualcosa dopo non dimostra un guasto definitivo del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-3-funzione-completa-indossa-e-attendi-la-classe-di-scenario-type-desiderata"></a>
#### 3. Funzione completa: indossa e attendi la classe di scenario type desiderata

**Parametri e flusso di esecuzione:**

- timeoutMs=2000 specifica l'attesa massima in millisecondi. Il controllo ogni 50 ms non invia riequipaggiamento. Il true di questa funzione personalizzata significa che il cliente vede già il type desiderato sul livello; questo è un controllo più forte dell'accettazione della richiesta Equipt restituita.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Parametri:** `layer` (Any), `type` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](IT-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](IT-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-equipt-integer-firme-c"></a>
### Firme C

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-parametri"></a>
### Parametri

- `layer` / layer - numero intero del livello dell'apparecchiatura. Mano destra - 1, sinistra - 2. Scegli uno slot per oggetti reali.
- `type` / type - un intero graphic di un oggetto, ad esempio 0x0F51 per un pugnale. Questo non è serial. Cerca qualsiasi hue nel contenuto caricato dello zaino e nei contenitori nidificati.

<a name="entry-api-uo-equipt-integer-valore-restituito"></a>
### Valore restituito

Questo modulo C# restituisce int: 1 se il cliente ha accettato la richiesta di outfit, 0 altrimenti. Passa due numeri interi (numero del livello e graphic); i valori stringa selezionano un contratto runtime diverso e non sono adatti a questo modulo. La chiamata non attende la conferma del server. Per il nome di un livello di stringa, utilizzare [UO.EquipT](IT-UO-Commands-06#entry-api-uo-equipt), che restituisce void.

<a name="entry-api-uo-equipt-integer-comportamento"></a>
### Comportamento

- Entrambi gli argomenti sono obbligatori. Prima FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; Non esiste una scelta separata per qualità, hue o nome.
- Il cliente controlla la bandiera indossabile, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se manca un articolo, il modulo null visualizza il messaggio Nessun articolo trovato; la forma numerica restituisce 0. Se devi selezionare un elemento specifico per colore/serial, utilizza FindType e Equip separati. [UO.Equip](IT-UO-Commands-06#entry-api-uo-equip) prende ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

<a name="entry-api-uo-equipt-integer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-equipt-integer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1-richiedi-lequipaggiamento-del-pugnale-tramite-graphic---script-diretto"></a>
#### 1. Richiedi l'equipaggiamento del pugnale tramite graphic - script diretto

**Parametri e flusso di esecuzione:**

- Entrambi gli argomenti sono numeri interi: strato 1 e graphic del pugnale. Il valore 1 conferma che la richiesta è stata accettata dal client anziché dal server.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2-controlla-lo-slot-dopo-la-richiesta---funzione-script"></a>
#### 2. Controlla lo slot dopo la richiesta - funzione script

**Parametri e flusso di esecuzione:**

- L'attesa non sostituisce il controllo: viene letto ciò che è effettivamente presente sul livello. Lo script non ripete il trasferimento all'infinito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3-indossalo-solo-quando-larticolo-richiesto-non-è-disponibile---classe-scenario"></a>
#### 3. Indossalo solo quando l'articolo richiesto non è disponibile - classe scenario

**Parametri e flusso di esecuzione:**

- Innanzitutto viene controllata l'attrezzatura attuale; Dopo una richiesta, la verifica è limitata a venti tentativi.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Parametri:** `layer` (Integer), `type` (Integer)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](IT-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](IT-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exec"></a>

[Українська](UO-Commands-07#entry-api-uo-exec) · [Русский](RU-UO-Commands-07#entry-api-uo-exec) · [English](EN-UO-Commands-06#entry-api-uo-exec) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exec) · [Français](FR-UO-Commands-06#entry-api-uo-exec) · [Italiano](IT-UO-Commands-06#entry-api-uo-exec) · [Español](ES-UO-Commands-06#entry-api-uo-exec) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exec) · [日本語](JA-UO-Commands-06#entry-api-uo-exec) · [한국어](KO-UO-Commands-06#entry-api-uo-exec)

<a name="entry-api-uo-exec-uoexec"></a>
## UO.Exec

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-exec-firme-c"></a>
### Firme C

```csharp
void UO.Exec(object? parameters);
```

Esegue un comando di gioco di testo o esegue un delegato C# registrato o un file C# caricato.

<a name="entry-api-uo-exec-parametri"></a>
### Parametri

- `parameters` - stringa di comando: ad esempio, "useskill Hiding", "exec Worker 42" o "exec Child.csx::Main 'north gate' 42". Un'espressione C# come 2+3 all'interno di una stringa non viene valutata automaticamente.

<a name="entry-api-uo-exec-valore-restituito"></a>
### Valore restituito

void: nessun risultato. Restituire il controllo non significa la fine del lancio o la conferma dell'azione di gioco da parte del server.

<a name="entry-api-uo-exec-comportamento"></a>
### Comportamento

`UO.FunRunning(name) == 0` può verificarsi anche subito dopo una richiesta di annullamento. Non significa che il callback precedente abbia terminato il blocco `finally`. Un altro `CallSub` o `Exec` con lo stesso nome locale viene ignorato finché il worker precedente non termina davvero.

- Per prima cosa viene controllato il registro locale RegisterRoutine. Sono supportati "Name args", "exec Name args" e "_exec Name args". Il delegato riceve string[]: l'argomento 42 rimane la stringa "42" e '00123' mantiene gli zeri iniziali. Le virgolette singole o doppie concatenano un argomento con spazi; '' specifica una stringa vuota. Una citazione non chiusa causa un errore. In questo percorso, la barra rovesciata viene mantenuta alla lettera; Non utilizzare la sintassi di escape C# all'interno del testo del comando già scritto.
- Il delegato locale viene eseguito in modo asincrono. Per attendere che finisca, usa FunRunning e WaitAsync. Il riavvio del nome attivo non crea una copia e non rimuove la pausa. L'errore dell'helper viene passato allo script principale al checkpoint.
- Le voci dei file caricati esplicitamente vengono avviate dal gestore corrente con il proprio Args e la propria durata. La semplice accettazione della richiesta di avvio non significa che il file abbia finito di funzionare.
- I normali comandi di gioco vengono passati al dispatcher nativo. Qui vengono memorizzati i contratti dei parametri del corrispondente comando UO; Print/Msg/Say/ConsolePrint/TextPrint combina il resto della riga in testo. Per tipi ed espressioni C# precisi, utilizzare una chiamata diretta come UO.UseSkill("Hiding"). Un comando sconosciuto, argomenti non validi o virgolette possono causare il rilevamento di un'eccezione da parte di try/catch.
- Alias ​​della console: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

<a name="entry-api-uo-exec-file-c-caricati"></a>
### File C# caricati

Oltre ai delegati locali, l'attuale gestore supporta voci C# caricate esplicitamente con una chiave come Child.csx::Main. SubExists e FunRunning accettano tale chiave; CallSub esegue il file senza Args e Exec("exec Child.csx::Main 'north gate' 42") passa Args. La chiave con spazi è racchiusa tra virgolette all'interno di Exec. È accettabile un nome breve univoco, un nome ambiguo non seleziona un file casuale. La registrazione locale ha la precedenza. Il lancio di un file ottiene il proprio contesto e la propria durata nel mondo/manager attuale; i delegati locali appartengono all'esecuzione che li ha registrati.

<a name="entry-api-uo-exec-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-exec-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.Exec("exec Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-exec-1-usa-labilità-selezionata---script-diretto"></a>
#### 1. Usa l'abilità selezionata - script diretto

**Parametri e flusso di esecuzione:**

- Nascondere è l'unico argomento per UseSkill. Entrando nel mondo, il cliente invia una richiesta per utilizzare l'abilità; il successo dell'occultamento è determinato dal server. Stessa operazione con chiamata diretta: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

<a name="entry-api-uo-exec-2-passa-letichetta-della-stringa-alla-procedura-locale---funzione-dello-script"></a>
#### 2. Passa l'etichetta della stringa alla procedura locale - funzione dello script

**Parametri e flusso di esecuzione:**

- SelectSavedRoute è definito di seguito e registra il nome del percorso selezionato. Le virgolette attorno a 00123 preservano gli zeri iniziali. Exec esegue il delegato registrato in modo asincrono. Il ciclo con FunRunning e WaitAsync attende esplicitamente che finisca, quindi lo script restituisce la stringa 00123. Questo è un salvataggio del nome dell'allenamento, non un comando di movimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

<a name="entry-api-uo-exec-3-esegui-un-osservatore-separato---classe-script"></a>
#### 3. Esegui un osservatore separato - Classe script

**Parametri e flusso di esecuzione:**

- Esegui questo script C#: RegisterRoutine associa il nome WeightWatch alla funzione dichiarata dell'esecuzione corrente. exec WeightWatch avvia tre misurazioni del peso a intervalli 1000 ms e non ne attende il completamento. Lo script principale rimane attivo mentre l'assistente locale è in esecuzione; L'assistente non ha un indice manager separato. Se l'attività è già in pausa, Exec ancora una volta non la riprende.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<a name="entry-api-uo-exec-4-carica-lo-script-dalla-cartella-con-spazi---script-diretto"></a>
#### 4. Carica lo script dalla cartella con spazi - script diretto

**Parametri e flusso di esecuzione:**

- Sostituisci il percorso con il file C# esistente con la tua procedura Main. startscript carica il file e chiede a Main di essere eseguito. Le virgolette appartengono al comando testuale; le barre rovesciate del percorso vengono mantenute. Vedere IDE per gli errori di avvio, poiché Exec non restituisce un riconoscimento.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exec-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-exec-uoexecparameters--uoexecstring"></a>
#### `UO.Exec(parameters)` — `UO.Exec(String)`

**Parametri:** `parameters` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](IT-Runtime-Helpers-2#helper-29a2deba6b49fe23).
- [`InjectionScript.Runtime.InjectionRuntime.Exec`](IT-Runtime-Helpers-6#helper-6751cde95d7a6bca).
- [`InjectionScript.Runtime.InjectionRuntime.Tokenize`](IT-Runtime-Helpers-5#helper-54572e913ee302db): `Tokenize(parameters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](IT-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(parts[1].Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`](IT-Runtime-Helpers-4#helper-4f59834924636595): `TryHandleLegacyConsoleCommand(command, rawArguments)`.
- [`InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`](IT-Runtime-Helpers-C#helper-c203c9d1727f4137): `NormalizeConsoleAlias(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`](IT-Runtime-Helpers-0#helper-00d4e9f87cda2172): `IsRemainderTextCommand(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](IT-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(token.Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`](IT-Runtime-Helpers-6#helper-6deb2edd03db077c): `CallNativeSubrutine(command, args)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))
            {
                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))
                    throw new NativeSubrutineException("Usage: exec script_function");
                bridge.Exec(parts[1].Text);
                return;
            }

            ConsoleToken[] arguments = parts.Skip(1).ToArray();
            string[] rawArguments = arguments.Select(token => token.Text).ToArray();
            if (TryHandleLegacyConsoleCommand(command, rawArguments))
                return;

            command = NormalizeConsoleAlias(command);
            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)
                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };
            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)
                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };
            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)
                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            InjectionValue[] args = arguments.Select(token => token.Quoted
                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();
            CallNativeSubrutine(command, args);
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exists"></a>

[Українська](UO-Commands-07#entry-api-uo-exists) · [Русский](RU-UO-Commands-07#entry-api-uo-exists) · [English](EN-UO-Commands-06#entry-api-uo-exists) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exists) · [Français](FR-UO-Commands-06#entry-api-uo-exists) · [Italiano](IT-UO-Commands-06#entry-api-uo-exists) · [Español](ES-UO-Commands-06#entry-api-uo-exists) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exists) · [日本語](JA-UO-Commands-06#entry-api-uo-exists) · [한국어](KO-UO-Commands-06#entry-api-uo-exists)

<a name="entry-api-uo-exists-uoexists"></a>
## UO.Exists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-exists-firme-c"></a>
### Firme C

```csharp
int UO.Exists(object? id);
```

Verifica la presenza di un oggetto non eliminato nel mondo locale del client.

<a name="entry-api-uo-exists-parametri"></a>
### Parametri

- `id` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione.

<a name="entry-api-uo-exists-valore-restituito"></a>
### Valore restituito

int 1 - serial ora si risolve nell'oggetto caricato o mobile. int 0 - l'oggetto è sconosciuto al client, cancellato o l'alias non è impostato. Questa non è una risposta del server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere sul server e fornire qui 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-exists-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.

<a name="entry-api-uo-exists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-exists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="entry-api-uo-exists-1-controlla-se-lo-zaino-è-disponibile---script-diretto"></a>
#### 1. Controlla se lo zaino è disponibile - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento backpack è un alias serial dello zaino del tuo personaggio.
- 1 non significa che il contenuto dello zaino sia già stato completamente ricevuto o che sia stato aperto.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-2-ricontrolla-la-funzione-salvata-serial---script"></a>
#### 2. Ricontrolla la funzione salvata serial - script

**Parametri e flusso di esecuzione:**

- target memorizza lo specifico serial. Il nuovo valore lasttarget non lo sostituirà.
- Dopo la pausa 500 ms, l'oggetto potrebbe non essere più visibile, quindi il controllo viene eseguito nuovamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-3-distinguere-la-formattazione-id-dalla-presenza-delloggetto---classe-script"></a>
#### 3. Distinguere la formattazione ID dalla presenza dell'oggetto - classe script

**Parametri e flusso di esecuzione:**

- GetSerial formatta il numero 1073746484 come 0x40001234 anche se non è presente alcun oggetto.
- Solo il controllo successivo riporta la presenza di questo serial nell'attuale mondo locale.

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
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exists-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](IT-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="entry-api-uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](IT-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](IT-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extchangeprofile"></a>

[Українська](UO-Commands-07#entry-api-uo-extchangeprofile) · [Русский](RU-UO-Commands-07#entry-api-uo-extchangeprofile) · [English](EN-UO-Commands-06#entry-api-uo-extchangeprofile) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extchangeprofile) · [Français](FR-UO-Commands-06#entry-api-uo-extchangeprofile) · [Italiano](IT-UO-Commands-06#entry-api-uo-extchangeprofile) · [Español](ES-UO-Commands-06#entry-api-uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) · [日本語](JA-UO-Commands-07#entry-api-uo-extchangeprofile) · [한국어](KO-UO-Commands-06#entry-api-uo-extchangeprofile)

<a name="entry-api-uo-extchangeprofile-uoextchangeprofile"></a>
## UO.ExtChangeProfile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-extchangeprofile-firme-c"></a>
### Firme C

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Modifica il profilo selezionato per la successiva connessione self-client quando la sessione viene disconnessa.

<a name="entry-api-uo-extchangeprofile-parametri"></a>
### Parametri

- `profileName` — Nome del profilo/personaggio salvato risolto da TryResolveProfileCharacter per il frammento selezionato. Un nome vuoto/sconosciuto dà -4.
- `shardName` — Nome del frammento opzionale. Un valore vuoto utilizza CurrentProfile.ServerName, World.ServerName o LastServerName.
- `charName` - Nome del carattere opzionale. Un valore vuoto utilizza il nome del profilo salvato.

<a name="entry-api-uo-extchangeprofile-valore-restituito"></a>
### Valore restituito

int: 0 — la selezione è preparata; -2 — la sessione del manager o la connessione/mondo di gioco è attiva; -3 — viene eseguito più di uno script; -4 - il nome/shard del profilo non è consentito.

<a name="entry-api-uo-extchangeprofile-comportamento"></a>
### Comportamento

- ChangeProfile passa frammento/carattere vuoto; ExtChangeProfile consente shard e caratteri espliciti. Nella sessione del manager, devi selezionare un'altra sessione in ClassicUO Manager: la sessione di corsa salva il suo profilo.
- In caso di successo, salva e scarica il profilo corrente, modifica LastServerName, salva le impostazioni e assegna il carattere successivo. La connessione stessa non si avvia; Connect viene richiamato separatamente.

<a name="entry-api-uo-extchangeprofile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-extchangeprofile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extchangeprofile-1-controlla-il-codice-di-errore-script-diretto"></a>
#### 1. Controlla il codice di errore: script diretto

**Parametri e flusso di esecuzione:**

- Utilizza il nome del profilo effettivamente salvato; un codice negativo descrive un guasto.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-extchangeprofile-2-nome-vuoto---funzione-dello-script"></a>
#### 2. Nome vuoto - funzione dello script

**Parametri e flusso di esecuzione:**

- Un client autonomo disabilitato senza altre violazioni restituisce -4 per un nome vuoto.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-extchangeprofile-3-connessione-dopo-la-selezione-riuscita---classe-di-script"></a>
#### 3. Connessione dopo la selezione riuscita - classe di script

**Parametri e flusso di esecuzione:**

- Connect viene chiamato solo dopo il codice 0; La risposta del server non è stata ancora confermata.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extchangeprofile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Parametri:** `profileName` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](IT-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Parametri:** `profileName` (Any), `shardName` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](IT-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Parametri:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](IT-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extendedinfo"></a>

[Українська](UO-Commands-07#entry-api-uo-extendedinfo) · [Русский](RU-UO-Commands-07#entry-api-uo-extendedinfo) · [English](EN-UO-Commands-06#entry-api-uo-extendedinfo) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extendedinfo) · [Français](FR-UO-Commands-06#entry-api-uo-extendedinfo) · [Italiano](IT-UO-Commands-06#entry-api-uo-extendedinfo) · [Español](ES-UO-Commands-06#entry-api-uo-extendedinfo) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) · [日本語](JA-UO-Commands-07#entry-api-uo-extendedinfo) · [한국어](KO-UO-Commands-06#entry-api-uo-extendedinfo)

<a name="entry-api-uo-extendedinfo-uoextendedinfo"></a>
## UO.ExtendedInfo

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-extendedinfo-firme-c"></a>
### Firme C

```csharp
dynamic UO.ExtendedInfo();
```

Restituisce quattro campi della configurazione della connessione client corrente.

<a name="entry-api-uo-extendedinfo-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-extendedinfo-valore-restituito"></a>
### Valore restituito

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="entry-api-uo-extendedinfo-comportamento"></a>
### Comportamento

- L'ordine dei campi è fisso. ClientPath e CurrentProfilePath sono percorsi client. GameServerAddress e GameServerPort leggono le impostazioni globali. GlobalSettings.IP/Porta: questo è l'indirizzo configurato, senza controllare l'effettiva sessione del peer manager. L'elenco non contiene una password e non richiede informazioni al server. Sono possibili valori vuoti prima di selezionare un profilo/connessione.

<a name="entry-api-uo-extendedinfo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-extendedinfo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extendedinfo-1-campi-di-output-script-diretto"></a>
#### 1. Campi di output: script diretto

**Parametri e flusso di esecuzione:**

- L'array contiene tipi misti, quindi viene utilizzato Convert.ToString.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-extendedinfo-2-stampa-indirizzo-e-porta---funzione-script"></a>
#### 2. Stampa indirizzo e porta - funzione script

**Parametri e flusso di esecuzione:**

- Gli indici 2 e 3 sono l'indirizzo e la porta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="entry-api-uo-extendedinfo-3-leggi-percorso-profilo---classe-script"></a>
#### 3. Leggi percorso profilo - Classe script

**Parametri e flusso di esecuzione:**

- Indice 1 — CurrentProfilePath, non ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extendedinfo-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](IT-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](IT-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](IT-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillinfowindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillinfowindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillinfowindow) · [English](EN-UO-Commands-06#entry-api-uo-fillinfowindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillinfowindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillinfowindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillinfowindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillinfowindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillinfowindow)

<a name="entry-api-uo-fillinfowindow-uofillinfowindow"></a>
## UO.FillInfoWindow

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-fillinfowindow-firme-c"></a>
### Firme C

```csharp
void UO.FillInfoWindow(object? s);
```

Aggiunge una riga a una finestra di testo e la visualizza.

<a name="entry-api-uo-fillinfowindow-parametri"></a>
### Parametri

- `s` — Testo della riga; il valore viene convertito in string.

<a name="entry-api-uo-fillinfowindow-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-fillinfowindow-comportamento"></a>
### Comportamento

- Le righe precedentemente accumulate vengono conservate fino al limite MaxTextWindowLines.
- TextPrint aggiunge una linea e mostra BadNewbieTextWindowGump stesso; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non un server gump e non UO.GetInfo.

<a name="entry-api-uo-fillinfowindow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-fillinfowindow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-1-mostra-riga---script-diretto"></a>
#### 1. Mostra riga - script diretto

**Parametri e flusso di esecuzione:**

- Il testo viene inviato alla finestra di testo del client.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-2-testo-da-variabile---funzione-script"></a>
#### 2. Testo da variabile - funzione script

**Parametri e flusso di esecuzione:**

- La stringa è formata dalla corrente locale HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillinfowindow-3-due-righe-consecutive-classe-di-script"></a>
#### 3. Due righe consecutive: classe di script

**Parametri e flusso di esecuzione:**

- Il secondo comando aggiunge secondo dopo primo.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillinfowindow-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Parametri:** `s` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](IT-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](IT-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillnewwindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillnewwindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillnewwindow) · [English](EN-UO-Commands-06#entry-api-uo-fillnewwindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillnewwindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillnewwindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillnewwindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-fillnewwindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillnewwindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillnewwindow)

<a name="entry-api-uo-fillnewwindow-uofillnewwindow"></a>
## UO.FillNewWindow

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-fillnewwindow-firme-c"></a>
### Firme C

```csharp
void UO.FillNewWindow(object? s);
```

Sostituisce il contenuto della finestra di testo del client con il testo fornito e mostra la finestra.

<a name="entry-api-uo-fillnewwindow-parametri"></a>
### Parametri

- `s` — Testo della riga; il valore viene convertito in string.

<a name="entry-api-uo-fillnewwindow-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-fillnewwindow-comportamento"></a>
### Comportamento

- Il nuovo testo sostituisce le righe precedenti con un solo aggiornamento della finestra.
- Per aggiungere una riga, usa `UO.FillInfoWindow(s)`. Per svuotare una finestra aperta, usa `UO.ClearInfoWindow()`.

<a name="entry-api-uo-fillnewwindow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-fillnewwindow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-1-mostra-riga---script-diretto"></a>
#### 1. Mostra riga - script diretto

**Parametri e flusso di esecuzione:**

- Il testo viene inviato alla finestra di testo del client.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-2-testo-da-variabile---funzione-script"></a>
#### 2. Testo da variabile - funzione script

**Parametri e flusso di esecuzione:**

- La stringa è formata dalla corrente locale HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="entry-api-uo-fillnewwindow-3-due-righe-consecutive-classe-di-script"></a>
#### 3. Due righe consecutive: classe di script

**Parametri e flusso di esecuzione:**

- Il secondo comando sostituisce il contenuto: ciò che resta è il secondo.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fillnewwindow-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Parametri:** `s` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextReplace` — `bridge.TextReplace(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextReplace(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterspeech"></a>

[Українська](UO-Commands-07#entry-api-uo-filterspeech) · [Русский](RU-UO-Commands-07#entry-api-uo-filterspeech) · [English](EN-UO-Commands-06#entry-api-uo-filterspeech) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterspeech) · [Français](FR-UO-Commands-06#entry-api-uo-filterspeech) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterspeech) · [Español](ES-UO-Commands-06#entry-api-uo-filterspeech) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterspeech) · [日本語](JA-UO-Commands-07#entry-api-uo-filterspeech) · [한국어](KO-UO-Commands-06#entry-api-uo-filterspeech)

<a name="entry-api-uo-filterspeech-uofilterspeech"></a>
## UO.FilterSpeech

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-filterspeech-firme-c"></a>
### Firme C

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Abilita o disabilita il filtro vocale del client.

<a name="entry-api-uo-filterspeech-parametri"></a>
### Parametri

- `enabled` — Valore opzionale: senza argomento, il filtro è attivato; 0 si spegne, l'int diverso da zero si accende.

<a name="entry-api-uo-filterspeech-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-filterspeech-comportamento"></a>
### Comportamento

- Scrive il flag normalizzato nello stato di runtime e lo passa al gestore. Il filtro influisce sull'elaborazione del client; gli eventi del server e altre impostazioni del registro rimangono separati.

<a name="entry-api-uo-filterspeech-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-filterspeech-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-1-abilita-senza-argomento---script-diretto"></a>
#### 1. Abilita senza argomento - script diretto

**Parametri e flusso di esecuzione:**

- Un numero zero di argomenti significa includere, non leggere.

```csharp
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-2-disattiva---funzione-script"></a>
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

<a name="entry-api-uo-filterspeech-3-attiva-e-disattiva---classe-di-script"></a>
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
<a name="entry-api-uo-filterspeech-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-filterspeech-uofilterspeech--uofilterspeech"></a>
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

<a name="entry-api-uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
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


<a name="entry-api-uo-filterweather"></a>

[Українська](UO-Commands-07#entry-api-uo-filterweather) · [Русский](RU-UO-Commands-07#entry-api-uo-filterweather) · [English](EN-UO-Commands-06#entry-api-uo-filterweather) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterweather) · [Français](FR-UO-Commands-06#entry-api-uo-filterweather) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterweather) · [Español](ES-UO-Commands-06#entry-api-uo-filterweather) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterweather) · [日本語](JA-UO-Commands-07#entry-api-uo-filterweather) · [한국어](KO-UO-Commands-06#entry-api-uo-filterweather)

<a name="entry-api-uo-filterweather-uofilterweather"></a>
## UO.FilterWeather

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-filterweather-firme-c"></a>
### Firme C

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

Abilita o disabilita il filtro meteo del client.

<a name="entry-api-uo-filterweather-parametri"></a>
### Parametri

- `enabled` — Valore opzionale: senza argomento, il filtro è attivato; 0 si spegne, l'int diverso da zero si accende.

<a name="entry-api-uo-filterweather-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="entry-api-uo-filterweather-comportamento"></a>
### Comportamento

- Scrive il flag normalizzato nello stato di runtime e lo passa al gestore. Il filtro influisce sull'elaborazione del client; gli eventi del server e altre impostazioni del registro rimangono separati.

<a name="entry-api-uo-filterweather-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-filterweather-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-1-abilita-senza-argomento---script-diretto"></a>
#### 1. Abilita senza argomento - script diretto

**Parametri e flusso di esecuzione:**

- Un numero zero di argomenti significa includere, non leggere.

```csharp
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-2-disattiva---funzione-script"></a>
#### 2. Disattiva - funzione script

**Parametri e flusso di esecuzione:**

- Un 0 esplicito disattiva il filtro client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="entry-api-uo-filterweather-3-attiva-e-disattiva---classe-di-script"></a>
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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterweather-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](IT-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="entry-api-uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**Parametri:** `enabled` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](IT-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findanytype"></a>

[Українська](UO-Commands-08#entry-api-uo-findanytype) · [Русский](RU-UO-Commands-08#entry-api-uo-findanytype) · [English](EN-UO-Commands-06#entry-api-uo-findanytype) · [Deutsch](DE-UO-Commands-06#entry-api-uo-findanytype) · [Français](FR-UO-Commands-07#entry-api-uo-findanytype) · [Italiano](IT-UO-Commands-06#entry-api-uo-findanytype) · [Español](ES-UO-Commands-06#entry-api-uo-findanytype) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-findanytype) · [日本語](JA-UO-Commands-07#entry-api-uo-findanytype) · [한국어](KO-UO-Commands-07#entry-api-uo-findanytype)

<a name="entry-api-uo-findanytype-uofindanytype"></a>
## UO.FindAnyType

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-findanytype-firme-c"></a>
### Firme C

```csharp
int UO.FindAnyType(object? distance, object? @type);
int UO.FindAnyType(object? distance, object? @type, object? type2);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29, object? type30);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29, object? type30, object? type31);
```

Trova il mobile caricato più vicino con uno dei corpi graphic indicati. Utilizzato per cercare un tipo specifico di creatura. Questa squadra non cerca oggetti nel baule o per terra: richiedono FindType/FindList.

<a name="entry-api-uo-findanytype-parametri"></a>
### Parametri

- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `type` — Grafica del corpo mobile, non dell'oggetto serial e non dell'oggetto graphic. Numero 0..65534 o stringa esadecimale, ad esempio 0x003B. Più valori vengono combinati come OR: il numero 5, la stringa "5|6" o un array semplice di numeri/stringhe numeriche. È possibile combinare array flat e argomenti individuali. L'ordine dei valori non stabilisce la priorità. Sono esclusi i token non numerici; una maschera completamente errata non trova nulla. Gli array nidificati non sono numeri e vengono ignorati come elementi non validi; le maschere multidimensionali non sono supportate.
- `type2` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type3` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type4` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type5` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type6` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type7` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type8` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type9` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type10` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type11` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type12` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type13` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type14` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type15` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type16` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type17` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type18` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type19` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type20` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type21` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type22` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type23` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type24` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type25` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type26` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type27` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type28` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type29` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type30` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type31` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con quelli precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.

<a name="entry-api-uo-findanytype-valore-restituito"></a>
### Valore restituito

int - serial del mobile selezionato o 0 se non ce n'è uno adatto. Questo è ID, non graphic/type, il numero di oggetti trovati o true/false: usa if (found != 0) { ... }, not find == true. Un ID trovato può essere passato a UO.AddObject, UO.Attack o UO.Follow, ma ogni azione di gioco viene chiamata separatamente.

<a name="entry-api-uo-findanytype-comportamento"></a>
### Comportamento

- La ricerca legge solo i cellulari già scaricati dal client; sono esclusi i record distrutti e Ignore. La chiamata stessa non apre la destinazione, non attacca, non raggiunge la destinazione e non richiede oggetti remoti dal server.
- La distanza è geometrica max(abs(dx),abs(dy)), non la lunghezza del percorso. La vicinanza non garantisce l'assenza di un muro o l'accessibilità ad un altro piano. Le condizioni possono cambiare al momento della restituzione.
- La vita, la furtività e la linea di vista non vengono controllate automaticamente. Se sono importanti, usa GetMobiles con aliveOnly/visibleOnly o i tuoi controlli. Avere un server con lo stato Nemico non rende idoneo alcun NPC.
- Non cambia FindItem, FindCount o GetFoundItems. Questi campi possono contenere i risultati di un altro comando precedente: utilizzare direttamente il ID restituito.
- Da 2 a 32 argomenti: distanza e a 31 maschera type. Un array piatto consente di passare più valori. Ogni valore successivo dopo type è ancora body/type, non hue o notorietà.
- Non esiste alcun filtro Z, notorietà, razza del giocatore o classe di abbigliamento per questo comando. Self NON è escluso: se il tuo graphic è incluso nella maschera e self non è in Ignore, puoi ottenere il tuo serial ad una distanza di 0.
- Seleziona quello più vicino; la stessa distanza è consentita dal più piccolo serial. -1/any/0xFFFF/empty maschera senza tipi concreti restituisce 0: il comando richiede almeno un type esplicito. I caratteri jolly quasi specifici type vengono ignorati.

<a name="entry-api-uo-findanytype-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-findanytype-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="entry-api-uo-findanytype-1-salva-la-creatura-più-vicina-del-tipo-desiderato---script-diretto"></a>
#### 1. Salva la creatura più vicina del tipo desiderato - script diretto

**Parametri e flusso di esecuzione:**

- 0x003B - body, non ID. Creatura restituita - ID dello specifico trovato mobile. La squadra non controlla Z, salute o aggressività.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-findanytype-2-matrice-di-viste-e-vista-aggiuntiva---funzione-script"></a>
#### 2. Matrice di viste e vista aggiuntiva - Funzione script

**Parametri e flusso di esecuzione:**

- corpi e 0x000C separati sono combinati. Se viene trovato self, questo esempio salterà semplicemente l'azione; non sta cercando il prossimo candidato. Per escludere self nella query stessa, utilizzare il filtro corrispondente GetMobiles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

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

<a name="entry-api-uo-findanytype-3-restituisce-la-distanza-alla-vista-desiderata-più-vicina---classe-di-script"></a>
#### 3. Restituisce la distanza alla vista desiderata più vicina - classe di script

**Parametri e flusso di esecuzione:**

- body - graphic, raggio - limite di ricerca X/Y. L'aiutante restituisce la distanza o il proprio codice -1; UO.FindAnyType stesso restituisce serial o 0.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findanytype-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-findanytype-uofindanytypedistance-type--uofindanytypeanyany"></a>
#### `UO.FindAnyType(distance, type)` — `UO.FindAnyType(Any,Any)`

**Parametri:** `distance` (Any), `type` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2--uofindanytypeanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2)` — `UO.FindAnyType(Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3--uofindanytypeanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3)` — `UO.FindAnyType(Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4--uofindanytypeanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4)` — `UO.FindAnyType(Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5--uofindanytypeanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6--uofindanytypeanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7--uofindanytypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8--uofindanytypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9--uofindanytypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10--uofindanytypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29-type30--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29, type30)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any), `type30` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29-type30-type31--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29, type30, type31)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any), `type30` (Any), `type31` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](IT-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](IT-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findatcoord"></a>

[Українська](UO-Commands-08#entry-api-uo-findatcoord) · [Русский](RU-UO-Commands-08#entry-api-uo-findatcoord) · [English](EN-UO-Commands-06#entry-api-uo-findatcoord) · [Deutsch](DE-UO-Commands-06#entry-api-uo-findatcoord) · [Français](FR-UO-Commands-07#entry-api-uo-findatcoord) · [Italiano](IT-UO-Commands-06#entry-api-uo-findatcoord) · [Español](ES-UO-Commands-06#entry-api-uo-findatcoord) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-findatcoord) · [日本語](JA-UO-Commands-07#entry-api-uo-findatcoord) · [한국어](KO-UO-Commands-07#entry-api-uo-findatcoord)

<a name="entry-api-uo-findatcoord-uofindatcoord"></a>
## UO.FindAtCoord

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-findatcoord-firme-c"></a>
### Firme C

```csharp
int UO.FindAtCoord(object? x, object? y);
```

Cerca gli oggetti del mondo caricati su un esatto riquadro X/Y della mappa corrente.

<a name="entry-api-uo-findatcoord-parametri"></a>
### Parametri

- `x` — coordinata mondiale orizzontale, int 0..65535. Obbligatorio; questi non sono pixel della finestra contenitore.
- `y` è la coordinata verticale del mondo, int 0..65535. Necessario. Non ci sono opzioni aggiuntive per Z, mappa, type o raggio.

<a name="entry-api-uo-findatcoord-valore-restituito"></a>
### Valore restituito

int - serial il primo elemento corrispondente nell'elenco dei risultati di quel cliente. 0: nessuna corrispondenza, carattere mancante/eliminato o coordinate esterne a 0..65535. Questo è il ID dell'oggetto, non il type, la quantità o bool. Tutti i bit 32 vengono salvati; controlla != 0, non == true e non > 0. Lo stesso ID viene scritto in FindItem().

<a name="entry-api-uo-findatcoord-comportamento"></a>
### Comportamento

- Controlla gli oggetti non eliminati a terra e sul cellulare, incluso il personaggio stesso in questa cella. Sono esclusi i contenuti di contenitori e oggetti indossati: i loro X/Y non possono essere considerati coordinate mondiali. I seriali sono esclusi dalla lista Ignore.
- Tutte le altezze Z ai dati X/Y sono adatte. FindDistance e FindVertical non limitano questa ricerca alla cella esatta. Sono visibili solo gli oggetti caricati del mondo attuale; le mappe orizzontali, statiche e di altro tipo non vengono caricate. I pacchetti non vengono inviati, la destinazione non viene aperta, gli elementi non vengono spostati.
- Ogni chiamata cancella prima la ricerca precedente. FindCount() conta gli oggetti, FindFullQuantity() somma le unità negli stack (Mobile ne aggiunge uno), GetFoundItems() restituisce quelli trovati serial. Viene cercato prima l'elemento, poi Mobile; all'interno delle raccolte si applica l'ordine di enumerazione corrente. Salva l'elenco per la ricerca successiva che sostituisce i risultati.
- L'ordine di selezione e i filtri sopra descrivono l'implementazione di questo client.

<a name="entry-api-uo-findatcoord-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-findatcoord-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="entry-api-uo-findatcoord-1-ottieni-uno-id---script-diretto"></a>
#### 1. Ottieni uno ID - script diretto

**Parametri e flusso di esecuzione:**

- 1445 e 1690 sono esempi di X/Y del mondo: sostituiscili con il tuo cellulare. id ne salva uno serial; HEX lo restituisce in esadecimale. != 0 controlla la presenza del risultato, non della quantità.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-findatcoord-2-visualizza-tutti-gli-oggetti-su-un-quadrato-di-caratteri---funzione-script"></a>
#### 2. Visualizza tutti gli oggetti su un quadrato di caratteri - funzione script

**Parametri e flusso di esecuzione:**

- x/y vengono letti dal carattere; ids salva l'elenco delle ricerche correnti. Ogni ID rappresenta un oggetto, incluso l'intero stack. GetType(id) legge graphic/body. Gli articoli non sono selezionati o utilizzati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-findatcoord-3-funzione-completa-countgraphicat---classe-di-script"></a>
#### 3. Funzione completa CountGraphicAt - classe di script

**Parametri e flusso di esecuzione:**

- CountGraphicAt(x, y, graphic) cerca una cella una volta, scorre la ID salvata e conta gli oggetti con la grafica desiderata. graphic=0x0EED – oro. Viene restituito il numero di oggetti/pile, non la somma di quelli e non true/false; una pila ne fa una. La funzione è completamente definita dopo Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findatcoord-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-findatcoord-uofindatcoordx-y--uofindatcoordanyany"></a>
#### `UO.FindAtCoord(x, y)` — `UO.FindAtCoord(Any,Any)`

**Parametri:** `x` (Any), `y` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-ec71b0cf54547db2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](IT-Runtime-Helpers-4#helper-43e7c07e39ca820d): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findatcoord": return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


