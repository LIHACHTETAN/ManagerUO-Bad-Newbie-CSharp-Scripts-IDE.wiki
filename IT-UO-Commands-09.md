# Comandi UO 9

<a name="entry-api-uo-getaltname"></a>

[Українська](UO-Commands-10#entry-api-uo-getaltname) · [Русский](RU-UO-Commands-10#entry-api-uo-getaltname) · [English](EN-UO-Commands-08#entry-api-uo-getaltname) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getaltname) · [Français](FR-UO-Commands-09#entry-api-uo-getaltname) · [Italiano](IT-UO-Commands-09#entry-api-uo-getaltname) · [Español](ES-UO-Commands-09#entry-api-uo-getaltname) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getaltname) · [日本語](JA-UO-Commands-09#entry-api-uo-getaltname) · [한국어](KO-UO-Commands-09#entry-api-uo-getaltname)

<a name="entry-api-uo-getaltname-uogetaltname"></a>
## UO.GetAltName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getaltname-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetAltName(object? objID);
```

Legge il titolo del personaggio noto al cliente: ad esempio professione o firma dopo il nome.

<a name="entry-api-uo-getaltname-parametri"></a>
### Parametri

- `objID` — Richiesto l'oggetto serial/ID, non type e non cliloc. Accetta int, stringa decimale/esadecimale, self, backpack, lasttarget, trovaelemento o nome AddObject. 0 significa nessun oggetto.

<a name="entry-api-uo-getaltname-valore-restituito"></a>
### Valore restituito

string — testo del campo Titolo per dispositivi mobili. Stringa vuota se il titolo è sconosciuto, l'oggetto non è un carattere o manca ID. Non è serial, un nome completo o un array di proprietà. GetAltName utilizza lo stesso campo di GetTitle.

<a name="entry-api-uo-getaltname-comportamento"></a>
### Comportamento

- La chiamata stessa legge i dati locali, non attende il server e non invia un solo clic. Per richiedere un nome/titolo utilizzare da solo ClickOnObject; la risposta arriva in modo asincrono.
- Per un carattere esistente è accettabile anche una stringa vuota. Il controllo Exists risponde ad un'altra domanda: se l'oggetto è caricato.
- In questa implementazione, il nome alternativo viene mappato nel campo Titolo del personaggio.

<a name="entry-api-uo-getaltname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getaltname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getaltname-1-titolo-del-tuo-personaggio-sceneggiatura-diretta"></a>
#### 1. Titolo del tuo personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ObjID=self — carattere del client corrente.
- titolo contiene solo il titolo; un campo vuoto non significa un errore di script.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="entry-api-uo-getaltname-2-controlla-il-carattere-selezionato---funzione-script"></a>
#### 2. Controlla il carattere selezionato - funzione script

**Parametri e flusso di esecuzione:**

- ObjID=id — serial dell'ultimo target. GetName e il titolo vengono letti separatamente.
- La destinazione dell'elemento non ha un campo Titolo e fornirà una stringa vuota.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getaltname-3-richiedi-il-nome-prima-della-lettura-classe-di-script"></a>
#### 3. Richiedi il nome prima della lettura: classe di script

**Parametri e flusso di esecuzione:**

- 350 — esempio di pausa in millisecondi dopo un singolo clic; questo non è un parametro getter.
- Il server potrebbe rispondere più tardi o non trasferire il titolo. Conserva la gestione della stringa vuota.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getaltname-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getaltname-uogetaltnameobjid--uogetaltnameany"></a>
#### `UO.GetAltName(objID)` — `UO.GetAltName(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-05c7e88d15fedf6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](IT-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarmor"></a>

[Українська](UO-Commands-10#entry-api-uo-getarmor) · [Русский](RU-UO-Commands-10#entry-api-uo-getarmor) · [English](EN-UO-Commands-08#entry-api-uo-getarmor) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getarmor) · [Français](FR-UO-Commands-09#entry-api-uo-getarmor) · [Italiano](IT-UO-Commands-09#entry-api-uo-getarmor) · [Español](ES-UO-Commands-09#entry-api-uo-getarmor) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarmor) · [日本語](JA-UO-Commands-09#entry-api-uo-getarmor) · [한국어](KO-UO-Commands-09#entry-api-uo-getarmor)

<a name="entry-api-uo-getarmor-uogetarmor"></a>
## UO.GetArmor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getarmor-firme-c"></a>
### Firme C

```csharp
int UO.GetArmor();
```

Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.

<a name="entry-api-uo-getarmor-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getarmor-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-getarmor-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PhysicalResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getarmor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getarmor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetArmor();
UO.Print("GetArmor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getarmor-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetArmor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getarmor-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetArmor();
    await Delay(500);
    var after = UO.GetArmor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getarmor-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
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

        var value = UO.GetArmor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarmor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getarmor-uogetarmor--uogetarmor"></a>
#### `UO.GetArmor()` — `UO.GetArmor()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`](IT-Runtime-Helpers-C#helper-c5e273cf908a5395).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](IT-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getarraylength"></a>

[Українська](UO-Commands-10#entry-api-uo-getarraylength) · [Русский](RU-UO-Commands-10#entry-api-uo-getarraylength) · [English](EN-UO-Commands-08#entry-api-uo-getarraylength) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getarraylength) · [Français](FR-UO-Commands-09#entry-api-uo-getarraylength) · [Italiano](IT-UO-Commands-09#entry-api-uo-getarraylength) · [Español](ES-UO-Commands-09#entry-api-uo-getarraylength) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getarraylength) · [日本語](JA-UO-Commands-09#entry-api-uo-getarraylength) · [한국어](KO-UO-Commands-09#entry-api-uo-getarraylength)

<a name="entry-api-uo-getarraylength-uogetarraylength"></a>
## UO.GetArrayLength

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getarraylength-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetArrayLength(object? arg);
```

Conta le celle immediate dell'array per un'iterazione limitata e una lettura sicura dell'indice.

<a name="entry-api-uo-getarraylength-parametri"></a>
### Parametri

<a name="entry-api-uo-getarraylength-valore-restituito"></a>
### Valore restituito

int >= 0. Un Array vuoto e un valore di altro tipo danno 0: il risultato da solo non può verificarne il tipo. Questa è una quantità, non un bool e non l'ultimo indice.

<a name="entry-api-uo-getarraylength-comportamento"></a>
### Comportamento

- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.
- Controlla il tipo di valore e legge Array.Length senza attraversare o sommare. la dichiarazione dei valori della variabile (2) crea tre celle, indici 0..2, comprese quelle vuote.
- Gli elementi nidificati non vengono conteggiati in modo ricorsivo. Per una stringa c'è Len, per Lista/Dizionario c'è il loro Count. UO.GetArrayLength è un nome compatibile per lo stesso assegno locale.

<a name="entry-api-uo-getarraylength-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getarraylength-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetArrayLength(new[] { 10, 20, 30 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getarraylength-1-aggiungi-quantità-da-un-elenco-limitato---script-diretto"></a>
#### 1. Aggiungi quantità da un elenco limitato - script diretto

**Parametri e flusso di esecuzione:**

- la dichiarazione degli importi variabili (2) crea tre voci. Il ciclo ripete gli indici 0..2 e restituisce 150. Le quantità vengono aggiunte dal ciclo, non da ArrayLength.
- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

<a name="entry-api-uo-getarraylength-2-contare-separatamente-punti-e-campi-di-coordinate---funzione-script"></a>
#### 2. Contare separatamente punti e campi di coordinate - funzione script

**Parametri e flusso di esecuzione:**

- Ci sono due punti dell'array nel percorso, ciascuno con tre celle di coordinate. Il risultato è 2|3, non sei. Il personaggio non si muove.
- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

<a name="entry-api-uo-getarraylength-3-controlla-primo-indice---classe-script"></a>
#### 3. Controlla Primo indice - Classe script

**Parametri e flusso di esecuzione:**

- La linea dà 0; Main non restituisce alcun percorso prima di accedere all'indice. Il controllo è adatto anche per un Array vuoto, ma non fa distinzione tra questi casi.
- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getarraylength-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getarraylength-uogetarraylengtharg--uogetarraylengthany"></a>
#### `UO.GetArrayLength(arg)` — `UO.GetArrayLength(Any)`

**Parametri:** `arg` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InternalSubrutines.GetArrayLength`](IT-Runtime-Helpers-E#helper-ee0f76bf3ef1645f).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getautobuydelay"></a>

<a name="entry-api-uo-getautobuydelay-uo-getautobuydelay"></a>
<a name="entry-api-uo-getautobuydelay-uogetautobuydelay"></a>
## UO.GetAutoBuyDelay

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-getautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

<a name="entry-api-uo-getautobuydelay-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetAutoBuyDelay();
```

<a name="entry-api-uo-getautobuydelay-scopo"></a>
### Scopo

ritardo degli acquisti automatici.

<a name="entry-api-uo-getautobuydelay-parametri"></a>
### Parametri

Nessun parametro.

<a name="entry-api-uo-getautobuydelay-valore-restituito"></a>
### Valore restituito

`dynamic` → CLR `int`.

Valore iniziale: `3`.

<a name="entry-api-uo-getautobuydelay-ambito"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="entry-api-uo-getautobuydelay-comportamento-reale"></a>
### Comportamento reale

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="entry-api-uo-getautobuydelay-esempi-autonomi"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-getautobuydelay-nella-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,GetAutoBuyDelay
```


<a name="entry-api-uo-getautoselldelay"></a>

<a name="entry-api-uo-getautoselldelay-uo-getautoselldelay"></a>
<a name="entry-api-uo-getautoselldelay-uogetautoselldelay"></a>
## UO.GetAutoSellDelay

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-getautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

<a name="entry-api-uo-getautoselldelay-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetAutoSellDelay();
```

<a name="entry-api-uo-getautoselldelay-scopo"></a>
### Scopo

ritardo delle vendite automatiche.

<a name="entry-api-uo-getautoselldelay-parametri"></a>
### Parametri

Nessun parametro.

<a name="entry-api-uo-getautoselldelay-valore-restituito"></a>
### Valore restituito

`dynamic` → CLR `int`.

Valore iniziale: `3`.

<a name="entry-api-uo-getautoselldelay-ambito"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="entry-api-uo-getautoselldelay-comportamento-reale"></a>
### Comportamento reale

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="entry-api-uo-getautoselldelay-esempi-autonomi"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-getautoselldelay-nella-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,GetAutoSellDelay
```


<a name="entry-api-uo-getbuffbarinfo"></a>

[Українська](UO-Commands-10#entry-api-uo-getbuffbarinfo) · [Русский](RU-UO-Commands-10#entry-api-uo-getbuffbarinfo) · [English](EN-UO-Commands-08#entry-api-uo-getbuffbarinfo) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Français](FR-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Italiano](IT-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [Español](ES-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getbuffbarinfo) · [日本語](JA-UO-Commands-09#entry-api-uo-getbuffbarinfo) · [한국어](KO-UO-Commands-09#entry-api-uo-getbuffbarinfo)

<a name="entry-api-uo-getbuffbarinfo-uogetbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getbuffbarinfo-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetBuffBarInfo();
```

Restituisce un'istantanea delle icone dei buff del personaggio corrente.

<a name="entry-api-uo-getbuffbarinfo-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getbuffbarinfo-valore-restituito"></a>
### Valore restituito

Matrice di righe di formato type|graphic|remainingMilliseconds|testo. remainingMilliseconds=-1 per Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

<a name="entry-api-uo-getbuffbarinfo-comportamento"></a>
### Comportamento

- I dati vengono presi da Player.BuffIcons.Values, senza una richiesta al server. Il valore remainingMilliseconds si riferisce al timer del client e potrebbe non essere aggiornato; -1 denota un timer indefinito, non un errore. Il testo può contenere | caratteri, quindi non è previsto che contenga esattamente quattro parole semplici.

<a name="entry-api-uo-getbuffbarinfo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getbuffbarinfo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getbuffbarinfo-1-visualizza-unistantanea-della-barra-dei-buff---script-diretto"></a>
#### 1. Visualizza un'istantanea della barra dei buff - script diretto

**Parametri e flusso di esecuzione:**

- Ogni riga contiene type, graphic, resto del timer e testo.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getbuffbarinfo-2-numero-di-potenziamenti-conosciuti---funzione-script"></a>
#### 2. Numero di potenziamenti conosciuti - funzione script

**Parametri e flusso di esecuzione:**

- La dimensione riflette le icone del client corrente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getbuffbarinfo-3-scatto-fresco-dopo-una-pausa---lezione-di-sceneggiatura"></a>
#### 3. Scatto fresco dopo una pausa - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- La nuova chiamata rilegge il set corrente; il vecchio array rimane un'istantanea.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getbuffbarinfo-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](IT-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcharslistforshard"></a>

[Українська](UO-Commands-10#entry-api-uo-getcharslistforshard) · [Русский](RU-UO-Commands-10#entry-api-uo-getcharslistforshard) · [English](EN-UO-Commands-08#entry-api-uo-getcharslistforshard) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Français](FR-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcharslistforshard) · [Español](ES-UO-Commands-09#entry-api-uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcharslistforshard) · [日本語](JA-UO-Commands-09#entry-api-uo-getcharslistforshard) · [한국어](KO-UO-Commands-09#entry-api-uo-getcharslistforshard)

<a name="entry-api-uo-getcharslistforshard-uogetcharslistforshard"></a>
## UO.GetCharsListForShard

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getcharslistforshard-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetCharsListForShard();
```

Restituisce i nomi dei personaggi dello shard corrente noto al client.

<a name="entry-api-uo-getcharslistforshard-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getcharslistforshard-valore-restituito"></a>
### Valore restituito

Matrice di stringhe. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.

<a name="entry-api-uo-getcharslistforshard-comportamento"></a>
### Comportamento

- La sessione del manager recita SessionControl.Characters. In modalità standalone, LastCharacterManager viene utilizzato prima per account/server; se la lista è vuota, leggi LoginScene.Caratteri senza nomi vuoti; quindi l'attuale Player.Name viene utilizzato come unico elemento.
- Questi sono nomi famosi a livello locale; il comando non richiede un elenco completo dal server e non garantisce l'aggiornamento della cache.

<a name="entry-api-uo-getcharslistforshard-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getcharslistforshard-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcharslistforshard-1-nomi-stampati-scrittura-diretta"></a>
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

<a name="entry-api-uo-getcharslistforshard-2-primo-nome-conosciuto-funzione-dello-script"></a>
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

<a name="entry-api-uo-getcharslistforshard-3-numero-di-nomi---classe-di-script"></a>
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
<a name="entry-api-uo-getcharslistforshard-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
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


<a name="entry-api-uo-getcliloc"></a>

[Українська](UO-Commands-10#entry-api-uo-getcliloc) · [Русский](RU-UO-Commands-11#entry-api-uo-getcliloc) · [English](EN-UO-Commands-08#entry-api-uo-getcliloc) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcliloc) · [Français](FR-UO-Commands-09#entry-api-uo-getcliloc) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcliloc) · [Español](ES-UO-Commands-09#entry-api-uo-getcliloc) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcliloc) · [日本語](JA-UO-Commands-09#entry-api-uo-getcliloc) · [한국어](KO-UO-Commands-09#entry-api-uo-getcliloc)

<a name="entry-api-uo-getcliloc-uogetcliloc"></a>
## UO.GetCliloc

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getcliloc-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetCliloc(object? objID);
```

Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.

<a name="entry-api-uo-getcliloc-parametri"></a>
### Parametri

- `objID` — Richiesto l'oggetto serial/ID, non type e non cliloc. Accetta int, stringa decimale/esadecimale, self, backpack, lasttarget, trovaelemento o nome AddObject. 0 significa nessun oggetto.

<a name="entry-api-uo-getcliloc-valore-restituito"></a>
### Valore restituito

string — nome e testo delle proprietà, separati da avanzamento riga, o solo la parte non vuota. Stringa vuota se ObjID=0 o se le proprietà non vengono ricevute. Questo è un testo già pronto; numerico ID cliloc e i parametri vengono restituiti da GetTooltipRec.

<a name="entry-api-uo-getcliloc-comportamento"></a>
### Comportamento

- Se la voce esiste già in OPL, il suo testo viene restituito immediatamente. Se non è presente alcuna voce, viene inviata una richiesta di proprietà e è prevista una risposta fino a 200 ms con un controllo ogni 10 ms. Una pausa non garantisce una risposta.
- Abbiamo bisogno di un oggetto accessibile e del supporto per le proprietà da parte del server. Un risultato vuoto non è una prova che l'oggetto non esiste: utilizzare Exists separatamente.
- Il testo può contenere markup del server. Non analizzare le proprietà numeriche in base alla posizione della riga; usa GetTooltipRec per questo.

<a name="entry-api-uo-getcliloc-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getcliloc-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcliloc-1-proprietà-delloggetto-nello-zaino-sceneggiatura-diretta"></a>
#### 1. Proprietà dell'oggetto nello zaino: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- FindType: oro 0x0EED, qualsiasi hue=-1, contenuto diretto backpack. ObjID=oggetto - trovato serial.
- Il risultato getter è il testo, non la quantità di oro. Per la quantità utilizzare FindCount(articolo).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcliloc-2-gestisci-nessuna-risposta---funzione-script"></a>
#### 2. Gestisci nessuna risposta - Funzione script

**Parametri e flusso di esecuzione:**

- ObjID=lasttarget deve puntare all'oggetto desiderato.
- Una stringa vuota viene elaborata separatamente; Non è necessario ripetere automaticamente la richiesta in un ciclo infinito.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetCliloc("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcliloc-3-salva-il-testo-fino-allazione-successiva-classe-di-script"></a>
#### 3. Salva il testo fino all'azione successiva: classe di script

**Parametri e flusso di esecuzione:**

- id e salvato sono variabili separate: l'univoco ID dell'oggetto e un'istantanea del suo testo.
- salvato non cambierà automaticamente se le proprietà sul server cambiano successivamente.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcliloc-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcliloc-uogetclilocobjid--uogetclilocany"></a>
#### `UO.GetCliloc(objID)` — `UO.GetCliloc(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-c73e33b424a5fa35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](IT-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getclilocbyid"></a>

[Українська](UO-Commands-10#entry-api-uo-getclilocbyid) · [Русский](RU-UO-Commands-11#entry-api-uo-getclilocbyid) · [English](EN-UO-Commands-08#entry-api-uo-getclilocbyid) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getclilocbyid) · [Français](FR-UO-Commands-09#entry-api-uo-getclilocbyid) · [Italiano](IT-UO-Commands-09#entry-api-uo-getclilocbyid) · [Español](ES-UO-Commands-09#entry-api-uo-getclilocbyid) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getclilocbyid) · [日本語](JA-UO-Commands-09#entry-api-uo-getclilocbyid) · [한국어](KO-UO-Commands-09#entry-api-uo-getclilocbyid)

<a name="entry-api-uo-getclilocbyid-uogetclilocbyid"></a>
## UO.GetClilocByID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getclilocbyid-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetClilocByID(object? clilocID, object? @params);
```

Traduce il modello clicoc dai file di gioco e sostituisce i parametri passati.

<a name="entry-api-uo-getclilocbyid-parametri"></a>
### Parametri

- `clilocID` - Obbligatorio int - ID di un messaggio localizzato, non serial di un oggetto e non graphic. Ad esempio, il numero dalla riga[0] del risultato GetTooltipRec.
- `params` — Array<string> obbligatorio di sostituzioni nell'ordine ~1_...~, ~2_...~. È consentito un valore scalare: diventa un array di una stringa. Per un modello senza parametri, puoi passare una stringa vuota. L'elemento #number si riferisce ad un altro clicoc. Gli elementi vengono convertiti in stringhe; È preferibile passare le stringhe in modo esplicito.

<a name="entry-api-uo-getclilocbyid-valore-restituito"></a>
### Valore restituito

string: modello tradotto con sostituzioni da Params. Se non è presente alcun caricatore cliloc, viene restituita una stringa vuota. Se ID è sconosciuto, caricato ClilocLoader restituisce il testo diagnostico MegaCliloc: mancante con questo numero e parametri sostituiti. Non restituisce clicoc ID o un segno di successo.

<a name="entry-api-uo-getclilocbyid-comportamento"></a>
### Comportamento

- Per le proprietà dell'oggetto, prima GetTooltipRec(ObjID): il numero del messaggio e l'oggetto sono diversi ID. Per il testo già pronto di tutte le proprietà, utilizzare GetTooltip(ObjID).

<a name="entry-api-uo-getclilocbyid-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getclilocbyid-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getclilocbyid-1-modello-senza-caratteri-jolly---script-diretto"></a>
#### 1. Modello senza caratteri jolly - script diretto

**Parametri e flusso di esecuzione:**

- ClilocID=1042971 — numero di esempio; sostituisci con quello che ti serve. Params è una stringa vuota passata come un singolo valore vuoto.
- Per un modello senza contrassegni jolly, un parametro vuoto non modifica il testo. Se il modello prevede dati, passare un array come nell'esempio seguente.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="entry-api-uo-getclilocbyid-2-passa-due-valori-funzione-script"></a>
#### 2. Passa due valori: funzione script

**Parametri e flusso di esecuzione:**

- ClilocID=1042971 è un esempio di modello. args[0] e args[1] occupano le posizioni del primo e del secondo parametro.
- La dichiarazione della variabile indice[1] crea due elementi: da 0 a 1. Utilizza il modello ID, che prevede parametri corrispondenti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="entry-api-uo-getclilocbyid-3-traduci-la-prima-proprietà-immobiliare---classe-di-script"></a>
#### 3. Traduci la prima proprietà immobiliare - classe di script

**Parametri e flusso di esecuzione:**

- Il primo argomento sono le proprietà clilocID; il secondo è la sua serie di parametri già pronti.
- Viene verificata la presenza di almeno un record. Tutti i parametri vengono ricevuti dal server e trasmessi insieme al loro ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getclilocbyid-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getclilocbyid-uogetclilocbyidclilocid-params--uogetclilocbyidanyany"></a>
#### `UO.GetClilocByID(clilocID, params)` — `UO.GetClilocByID(Any,Any)`

**Parametri:** `clilocID` (Any), `params` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-95f80075846420fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](IT-Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](IT-Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcoldresist"></a>

[Українська](UO-Commands-11#entry-api-uo-getcoldresist) · [Русский](RU-UO-Commands-11#entry-api-uo-getcoldresist) · [English](EN-UO-Commands-08#entry-api-uo-getcoldresist) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcoldresist) · [Français](FR-UO-Commands-09#entry-api-uo-getcoldresist) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcoldresist) · [Español](ES-UO-Commands-09#entry-api-uo-getcoldresist) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcoldresist) · [日本語](JA-UO-Commands-10#entry-api-uo-getcoldresist) · [한국어](KO-UO-Commands-09#entry-api-uo-getcoldresist)

<a name="entry-api-uo-getcoldresist-uogetcoldresist"></a>
## UO.GetColdResist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getcoldresist-firme-c"></a>
### Firme C

```csharp
int UO.GetColdResist();
```

Legge il campo di resistenza del personaggio attuale: freddo.

<a name="entry-api-uo-getcoldresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getcoldresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-getcoldresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.ColdResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcoldresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getcoldresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetColdResist();
UO.Print("GetColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getcoldresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getcoldresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetColdResist();
    await Delay(500);
    var after = UO.GetColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getcoldresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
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

        var value = UO.GetColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcoldresist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcoldresist-uogetcoldresist--uogetcoldresist"></a>
#### `UO.GetColdResist()` — `UO.GetColdResist()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`](IT-Runtime-Helpers-3#helper-382e3a79cf31bede).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](IT-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcolor"></a>

[Українська](UO-Commands-11#entry-api-uo-getcolor) · [Русский](RU-UO-Commands-11#entry-api-uo-getcolor) · [English](EN-UO-Commands-08#entry-api-uo-getcolor) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcolor) · [Français](FR-UO-Commands-09#entry-api-uo-getcolor) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcolor) · [Español](ES-UO-Commands-09#entry-api-uo-getcolor) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcolor) · [日本語](JA-UO-Commands-10#entry-api-uo-getcolor) · [한국어](KO-UO-Commands-09#entry-api-uo-getcolor)

<a name="entry-api-uo-getcolor-uogetcolor"></a>
## UO.GetColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getcolor-firme-c"></a>
### Firme C

```csharp
string UO.GetColor();
string UO.GetColor(object? id);
```

Legge l'oggetto hue e lo formatta come una stringa esadecimale.

<a name="entry-api-uo-getcolor-parametri"></a>
### Parametri

- `id` è il Serial/ID dell'oggetto, non graphic/type. Numero, stringa esadecimale, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. La forma registrata senza argomenti utilizza self.

<a name="entry-api-uo-getcolor-valore-restituito"></a>
### Valore restituito

string della forma "0x0481" - codice hue/colore, quattro cifre esadecimali dopo 0x. Per un oggetto mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non verniciato. Il colore non è graphic/type o unico serial.

<a name="entry-api-uo-getcolor-comportamento"></a>
### Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di una particolare azione.

<a name="entry-api-uo-getcolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getcolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getcolor-1-scopri-il-colore-dellultimo-oggetto-sceneggiatura-diretta"></a>
#### 1. Scopri il colore dell'ultimo oggetto: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- id=lastobject - ultimo oggetto utilizzato.
- Il risultato è già una stringa esadecimale e non richiede Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="entry-api-uo-getcolor-2-cerca-un-oggetto-dello-stesso-colore---funzione-script"></a>
#### 2. Cerca un oggetto dello stesso colore - funzione script

**Parametri e flusso di esecuzione:**

- type e hue sono caratteristiche diverse del campione; FindType accetta entrambe le rappresentazioni esadecimali.
- corrispondenza - trovato serial o una stringa vuota. Il colore non sostituisce type.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcolor-3-converti-hue-in-numero-intero-per-il-confronto---classe-di-script"></a>
#### 3. Converti hue in numero intero per il confronto - classe di script

**Parametri e flusso di esecuzione:**

- GetColor legge self; Hex2Int converte il testo esadecimale in int.
- Il null hue di per sé non dice se un personaggio è presente nel mondo.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcolor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcolor-uogetcolor--uogetcolor"></a>
#### `UO.GetColor()` — `UO.GetColor()`

**Parametri:** Nessun parametro.

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](IT-Runtime-Helpers-A#helper-a117d7a67f05eab0).
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](IT-Runtime-Helpers-4#helper-49b7f200a40f5edb): `GetColor(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

<a name="entry-api-uo-getcolor-uogetcolorid--uogetcolorany"></a>
#### `UO.GetColor(id)` — `UO.GetColor(Any)`

**Parametri:** `id` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](IT-Runtime-Helpers-4#helper-49b7f200a40f5edb).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](IT-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcontent"></a>

[Українська](UO-Commands-11#entry-api-uo-getcontent) · [Русский](RU-UO-Commands-11#entry-api-uo-getcontent) · [English](EN-UO-Commands-08#entry-api-uo-getcontent) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcontent) · [Français](FR-UO-Commands-09#entry-api-uo-getcontent) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcontent) · [Español](ES-UO-Commands-09#entry-api-uo-getcontent) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcontent) · [日本語](JA-UO-Commands-10#entry-api-uo-getcontent) · [한국어](KO-UO-Commands-09#entry-api-uo-getcontent)

<a name="entry-api-uo-getcontent-uogetcontent"></a>
## UO.GetContent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getcontent-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetContent(object? id);
```

Legge il contenuto diretto di un contenitore o di oggetti caricati a terra.

<a name="entry-api-uo-getcontent-parametri"></a>
### Parametri

- `id` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type. Le righe my/backpack selezionano lo zaino. Seleziona solo il terreno esplicito 0, "0" o "ground". Un alias sconosciuto, uno zaino mancante, un ID negativo o un tipo di valore inappropriato risultano in un array vuoto.

<a name="entry-api-uo-getcontent-valore-restituito"></a>
### Valore restituito

Array<int> - serial of each direct child. Per ground/0 - articoli fuori dai contenitori; Vengono presi in considerazione entrambi i normali segni al suolo 0 e 0xFFFFFFFF. Senza voci, viene restituito un Array vuoto. L'elenco contiene ID, non type e nessun livello.

<a name="entry-api-uo-getcontent-comportamento"></a>
### Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Non è previsto l'attraversamento ricorsivo di sacchetti annidati, l'ordinamento della distanza, il filtro Ignore o FindDistance/FindVertical. La normale istantanea FindType rimane invariata.
- Uno scrigno non aperto può apparire vuoto: l'assenza dei dati ricevuti non dimostra che il server sia vuoto. Per prima cosa utilizzare il contenitore aperto e attendere il suo contenuto.

<a name="entry-api-uo-getcontent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getcontent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetContent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcontent-1-ottieni-la-dimensione-dellelenco-script-diretto"></a>
#### 1. Ottieni la dimensione dell'elenco: script diretto

**Parametri e flusso di esecuzione:**

- ID="backpack" - zaino del personaggio attuale, solo oggetti nidificati diretti.
- Lunghezza - numero di record/ID. Questo non è l'importo dell'importo in pile. L'elenco vuoto dà 0.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getcontent-2-attraversa-tutto-trovato-id---funzione-script"></a>
#### 2. Attraversa tutto trovato ID - funzione script

**Parametri e flusso di esecuzione:**

- ID="backpack" - zaino del personaggio attuale, solo oggetti nidificati diretti.
- elementi[i] — numerico serial. Hex viene utilizzato solo per l'output. Il ciclo non accede all'ultimo indice.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetContent("backpack");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getcontent-3-controlla-il-primo-record-prima-di-leggere---classe-di-script"></a>
#### 3. Controlla il primo record prima di leggere - Classe di script

**Parametri e flusso di esecuzione:**

- ID="backpack" - zaino del personaggio attuale, solo oggetti nidificati diretti.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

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
        var items = UO.GetContent("backpack");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getcontent-4-ottieni-tutti-gli-oggetti-terrestri-scaricati-script-diretto"></a>
#### 4. Ottieni tutti gli oggetti terrestri scaricati: script diretto

**Parametri e flusso di esecuzione:**

- ID="ground" seleziona esplicitamente il terreno. NPC/giocatori non sono inclusi in questo elenco.
- Il raggio di ricerca qui non è limitato a FindDistance. Per il filtro type e la distanza c'è GetWorldItems(type,colore,distanza).

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcontent-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcontent-uogetcontentid--uogetcontentany"></a>
#### `UO.GetContent(id)` — `UO.GetContent(Any)`

**Parametri:** `id` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b1d6f5673537865d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](IT-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](IT-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getcontextmenu"></a>

[Українська](UO-Commands-11#entry-api-uo-getcontextmenu) · [Русский](RU-UO-Commands-11#entry-api-uo-getcontextmenu) · [English](EN-UO-Commands-08#entry-api-uo-getcontextmenu) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getcontextmenu) · [Français](FR-UO-Commands-09#entry-api-uo-getcontextmenu) · [Italiano](IT-UO-Commands-09#entry-api-uo-getcontextmenu) · [Español](ES-UO-Commands-09#entry-api-uo-getcontextmenu) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getcontextmenu) · [日本語](JA-UO-Commands-10#entry-api-uo-getcontextmenu) · [한국어](KO-UO-Commands-09#entry-api-uo-getcontextmenu)

<a name="entry-api-uo-getcontextmenu-uogetcontextmenu"></a>
## UO.GetContextMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getcontextmenu-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetContextMenu();
```

Legge le stringhe di elementi del modello di menu contestuale corrente.

<a name="entry-api-uo-getcontextmenu-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getcontextmenu-valore-restituito"></a>
### Valore restituito

Array di stringhe da ServerMenus.Context.GetBadNewbieItems(); se non è presente alcun modello, un array vuoto.

<a name="entry-api-uo-getcontextmenu-comportamento"></a>
### Comportamento

- Non invia RequestContextMenu e non attende una risposta dal server. Per ottenere un nuovo menu, richiederlo prima separatamente e attendere la visualizzazione del modello. ClearContextMenu cancella il modello dopo la lettura.

<a name="entry-api-uo-getcontextmenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getcontextmenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetContextMenu();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getcontextmenu-1-leggi-il-menu-corrente---script-diretto"></a>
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

<a name="entry-api-uo-getcontextmenu-2-richiedi-e-leggi-più-tardi---funzione-script"></a>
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

<a name="entry-api-uo-getcontextmenu-3-istantanea-prima-della-pulizia-classe-di-script"></a>
#### 3. Istantanea prima della pulizia: classe di script

**Parametri e flusso di esecuzione:**

- L'array salvato non scompare dopo aver cancellato il modello di menu.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getcontextmenu-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getcontextmenu-uogetcontextmenu--uogetcontextmenu"></a>
#### `UO.GetContextMenu()` — `UO.GetContextMenu()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-5b1e5fe065df28d0).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetContextMenu())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContextMenu`](IT-Runtime-Helpers-5#helper-5aa8284336e1c877): `bridge.GetContextMenu()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdead"></a>

[Українська](UO-Commands-11#entry-api-uo-getdead) · [Русский](RU-UO-Commands-11#entry-api-uo-getdead) · [English](EN-UO-Commands-08#entry-api-uo-getdead) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdead) · [Français](FR-UO-Commands-09#entry-api-uo-getdead) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdead) · [Español](ES-UO-Commands-09#entry-api-uo-getdead) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdead) · [日本語](JA-UO-Commands-10#entry-api-uo-getdead) · [한국어](KO-UO-Commands-09#entry-api-uo-getdead)

<a name="entry-api-uo-getdead-uogetdead"></a>
## UO.GetDead

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getdead-firme-c"></a>
### Firme C

```csharp
int UO.GetDead();
int UO.GetDead(object? value);
```

Controlla la morte del personaggio.

<a name="entry-api-uo-getdead-parametri"></a>
### Parametri

- `value` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="entry-api-uo-getdead-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsDead, 0 non ha segno o mobile è assente. HP=0 di per sé non significa morte.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-getdead-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="entry-api-uo-getdead-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getdead-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDead();
UO.Print("GetDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdead-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

```csharp
var active = UO.GetDead();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdead-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdead-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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
        var before = UO.GetDead();
        await Delay(500);
        var after = UO.GetDead();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdead-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdead-uogetdead--uogetdead"></a>
#### `UO.GetDead()` — `UO.GetDead()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](IT-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-2#helper-25b0ad81b2febc54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getdead-uogetdeadvalue--uogetdeadany"></a>
#### `UO.GetDead(value)` — `UO.GetDead(Any)`

**Parametri:** `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`](IT-Runtime-Helpers-1#helper-121f7cf3eb269d76).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-8#helper-8711857b1baa1674).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdex"></a>

[Українська](UO-Commands-11#entry-api-uo-getdex) · [Русский](RU-UO-Commands-11#entry-api-uo-getdex) · [English](EN-UO-Commands-08#entry-api-uo-getdex) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdex) · [Français](FR-UO-Commands-09#entry-api-uo-getdex) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdex) · [Español](ES-UO-Commands-09#entry-api-uo-getdex) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdex) · [日本語](JA-UO-Commands-10#entry-api-uo-getdex) · [한국어](KO-UO-Commands-09#entry-api-uo-getdex)

<a name="entry-api-uo-getdex-uogetdex"></a>
## UO.GetDex

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getdex-firme-c"></a>
### Firme C

```csharp
int UO.GetDex();
int UO.GetDex(object? objID);
```

Legge l'agilità attuale (Dexterity, DEX) del personaggio.

<a name="entry-api-uo-getdex-parametri"></a>
### Parametri

- `objID` — ObjID solo nella forma mostrata, con un argomento: numero di carattere serial, stringa esadecimale decimale/0x, "self", "lasttarget" o nome AddObject. Seleziona un oggetto diverso da graphic/type. Senza argomenti, viene letto il carattere corrente.

<a name="entry-api-uo-getdex-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="entry-api-uo-getdex-comportamento"></a>
### Comportamento

- Sono supportati () per self e (ObjID) per un oggetto esplicito. Non ci sono altri argomenti facoltativi.
- Legge Player.Dexterity se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.
- ExecuteClientApiCompatibility.Arg prima risolve il nome dell'oggetto, quindi converte il numero. Una stringa non numerica sconosciuta provoca un errore di conversione, non un obiettivo. double è ridotto a int, Array/void è ridotto a 0. Per selezionare un personaggio, usa il serial corretto, non tali trasformazioni.

<a name="entry-api-uo-getdex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getdex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDex();
UO.Print("GetDex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdex-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.GetDex();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdex-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetDex();
    await Delay(1000);
    var after = UO.GetDex();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getdex-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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

        var value = UO.GetDex();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getdex-4-seleziona-il-carattere-tramite-serial-e-il-nome-delloggetto---script-diretto"></a>
#### 4. Seleziona il carattere tramite serial e il nome dell'oggetto - script diretto

**Parametri e flusso di esecuzione:**

- id è il risultato di UO.Self(), non type. AddObject memorizza ID come statSubject senza ambito perché è specificato il secondo argomento. Entrambe le chiamate selezionano lo stesso carattere, ma le letture non sono atomiche.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetDex(id);
    var byName = UO.GetDex("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdex-uogetdex--uogetdex"></a>
#### `UO.GetDex()` — `UO.GetDex()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDex]`](IT-Runtime-Helpers-A#helper-ab10d4cba05146e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getdex-uogetdexobjid--uogetdexany"></a>
#### `UO.GetDex(objID)` — `UO.GetDex(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-8#helper-8f87827c430449b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`](IT-Runtime-Helpers-1#helper-12bac4ff36dd5626): `bridge.GetDexterity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getdex": return new InjectionValue(arguments.Length > 0 ? bridge.GetDexterity(Arg(0)) : bridge.Dexterity);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdexterity"></a>

[Українська](UO-Commands-11#entry-api-uo-getdexterity) · [Русский](RU-UO-Commands-11#entry-api-uo-getdexterity) · [English](EN-UO-Commands-08#entry-api-uo-getdexterity) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdexterity) · [Français](FR-UO-Commands-09#entry-api-uo-getdexterity) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdexterity) · [Español](ES-UO-Commands-09#entry-api-uo-getdexterity) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdexterity) · [日本語](JA-UO-Commands-10#entry-api-uo-getdexterity) · [한국어](KO-UO-Commands-09#entry-api-uo-getdexterity)

<a name="entry-api-uo-getdexterity-uogetdexterity"></a>
## UO.GetDexterity

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getdexterity-firme-c"></a>
### Firme C

```csharp
int UO.GetDexterity();
```

Legge l'agilità attuale (Dexterity, DEX) del personaggio.

<a name="entry-api-uo-getdexterity-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getdexterity-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="entry-api-uo-getdexterity-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Dexterity se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool. `UO.Dex()`, `UO.Dexterity()`, `UO.GetDex()`, `UO.GetDexterity()`.

<a name="entry-api-uo-getdexterity-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getdexterity-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDexterity();
UO.Print("GetDexterity: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdexterity-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.GetDexterity();
UO.Print("Dexterity: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdexterity-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetDexterity();
    await Delay(1000);
    var after = UO.GetDexterity();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getdexterity-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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

        var value = UO.GetDexterity();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdexterity-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdexterity-uogetdexterity--uogetdexterity"></a>
#### `UO.GetDexterity()` — `UO.GetDexterity()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDexterity]`](IT-Runtime-Helpers-8#helper-8cb3f404e4bef89a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getdir"></a>

<a name="entry-api-uo-getdir-uogetdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="entry-api-uo-getdir-uo-getdir-firme-c"></a>
<a name="entry-api-uo-getdir-firme-c"></a>
### Firme C

```csharp
int UO.GetDir();
int UO.GetDir(object? id);
```

Legge la direzione del carattere dal modello client.

<a name="entry-api-uo-getdir-uo-getdir-parametri"></a>
<a name="entry-api-uo-getdir-parametri"></a>
### Parametri

- `id` — Oggetto opzionale solo nelle forme a parametro singolo specificate: serial numero/stringa esadecimale, "self", "lasttarget" o nome AddObject. Questo non è graphic/type. Senza discussione si legge il proprio carattere. Prima di leggere un altro oggetto, controlla UO.Exists; un nome sconosciuto non apre l'ambito.

<a name="entry-api-uo-getdir-uo-getdir-valore-restituito"></a>
<a name="entry-api-uo-getdir-valore-restituito"></a>
### Valore restituito

int — direzione mobile senza bit di corsa: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per sconosciuto, mobile restituisce 0, che significa anche nord.

<a name="entry-api-uo-getdir-uo-getdir-comportamento"></a>
<a name="entry-api-uo-getdir-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdir-uo-getdir-script-c-autonomi"></a>
<a name="entry-api-uo-getdir-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getdir-uo-getdir-esempio-semplice"></a>
<a name="entry-api-uo-getdir-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdir-uo-getdir-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
<a name="entry-api-uo-getdir-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdir-uo-getdir-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
<a name="entry-api-uo-getdir-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdir-uo-getdir-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
<a name="entry-api-uo-getdir-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
#### 3. Leggi la proprietà dell'oggetto selezionato - classe script

**Parametri e flusso di esecuzione:**

- Il singolo argomento seleziona l'oggetto lasttarget; il suo serial deve essere noto al cliente. Il grafico/type non viene trasferito qui.
- I dati di un altro oggetto potrebbero essere sconosciuti anche se Exists è positivo. Per le coordinate di un oggetto in una borsa si ottiene la posizione del contenitore e non il punto mondiale.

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
            var targetValue = UO.GetDir("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdir-uo-getdir-implementazione-del-comando"></a>
<a name="entry-api-uo-getdir-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdir-uo-getdir-uogetdir--uogetdir"></a>
<a name="entry-api-uo-getdir-uogetdir--uogetdir"></a>
#### `UO.GetDir()` — `UO.GetDir()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-F#helper-f980607d06f5862f).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-F#helper-fd1142a34d004147): `GetDir("self")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```

<a name="entry-api-uo-getdir-uo-getdir-uogetdirid--uogetdirinteger"></a>
<a name="entry-api-uo-getdir-uogetdirid--uogetdirinteger"></a>
#### `UO.GetDir(id)` — `UO.GetDir(Integer)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-5#helper-524e6476c4489f1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir(int id) => bridge.GetDir(id);
```

<a name="entry-api-uo-getdir-uo-getdir-uogetdirid--uogetdirstring"></a>
<a name="entry-api-uo-getdir-uogetdirid--uogetdirstring"></a>
#### `UO.GetDir(id)` — `UO.GetDir(String)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-F#helper-fd1142a34d004147).
- [`InjectionScript.Runtime.InjectionApiUO.GetDir`](IT-Runtime-Helpers-5#helper-524e6476c4489f1e): `GetDir(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getdir-uo-getdirection"></a>


<a name="entry-api-uo-getdirection"></a>

<a name="entry-api-uo-getdirection-uogetdirection"></a>
## UO.GetDirection

[Українська](UO-Topic-movement#uo-getdirection) · [Русский](RU-UO-Topic-movement#uo-getdirection) · [English](EN-UO-Topic-movement#uo-getdirection) · [Deutsch](DE-UO-Topic-movement#uo-getdirection) · [Français](FR-UO-Topic-movement#uo-getdirection) · [Italiano](IT-UO-Topic-movement#uo-getdirection) · [Español](ES-UO-Topic-movement#uo-getdirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdirection) · [日本語](JA-UO-Topic-movement#uo-getdirection) · [한국어](KO-UO-Topic-movement#uo-getdirection)

<a name="entry-api-uo-getdirection-uo-getdirection-firme-c"></a>
<a name="entry-api-uo-getdirection-firme-c"></a>
### Firme C

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? objID);
```

Legge la direzione del carattere dal modello client.

<a name="entry-api-uo-getdirection-uo-getdirection-parametri"></a>
<a name="entry-api-uo-getdirection-parametri"></a>
### Parametri

- `objID` — Oggetto opzionale solo nelle forme a parametro singolo specificate: serial numero/stringa esadecimale, "self", "lasttarget" o nome AddObject. Questo non è graphic/type. Senza discussione si legge il proprio carattere. Prima di leggere un altro oggetto, controlla UO.Exists; un nome sconosciuto non apre l'ambito.

<a name="entry-api-uo-getdirection-uo-getdirection-valore-restituito"></a>
<a name="entry-api-uo-getdirection-valore-restituito"></a>
### Valore restituito

int — direzione mobile senza bit di corsa: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per sconosciuto, mobile restituisce 0, che significa anche nord.

<a name="entry-api-uo-getdirection-uo-getdirection-comportamento"></a>
<a name="entry-api-uo-getdirection-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdirection-uo-getdirection-script-c-autonomi"></a>
<a name="entry-api-uo-getdirection-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getdirection-uo-getdirection-esempio-semplice"></a>
<a name="entry-api-uo-getdirection-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdirection-uo-getdirection-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
<a name="entry-api-uo-getdirection-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene memorizzata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="entry-api-uo-getdirection-uo-getdirection-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
<a name="entry-api-uo-getdirection-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdirection-uo-getdirection-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
<a name="entry-api-uo-getdirection-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
#### 3. Leggi la proprietà dell'oggetto selezionato - classe script

**Parametri e flusso di esecuzione:**

- Il singolo argomento seleziona l'oggetto lasttarget; il suo serial deve essere noto al cliente. Il grafico/type non viene trasferito qui.
- I dati di un altro oggetto potrebbero essere sconosciuti anche se Exists è positivo. Per le coordinate di un oggetto in una borsa si ottiene la posizione del contenitore e non il punto mondiale.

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
            var targetValue = UO.GetDirection("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdirection-uo-getdirection-implementazione-del-comando"></a>
<a name="entry-api-uo-getdirection-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdirection-uo-getdirection-uogetdirection--uogetdirection"></a>
<a name="entry-api-uo-getdirection-uogetdirection--uogetdirection"></a>
#### `UO.GetDirection()` — `UO.GetDirection()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDirection]`](IT-Runtime-Helpers-E#helper-e83f04da6df95964).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getdirection-uo-getdirection-uogetdirectionobjid--uogetdirectionany"></a>
<a name="entry-api-uo-getdirection-uogetdirectionobjid--uogetdirectionany"></a>
#### `UO.GetDirection(objID)` — `UO.GetDirection(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-d349da02eec52ab6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getdirection-uo-getpatharray"></a>


<a name="entry-api-uo-getdistance"></a>

[Українська](UO-Commands-11#entry-api-uo-getdistance) · [Русский](RU-UO-Commands-11#entry-api-uo-getdistance) · [English](EN-UO-Commands-09#entry-api-uo-getdistance) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getdistance) · [Français](FR-UO-Commands-10#entry-api-uo-getdistance) · [Italiano](IT-UO-Commands-09#entry-api-uo-getdistance) · [Español](ES-UO-Commands-09#entry-api-uo-getdistance) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getdistance) · [日本語](JA-UO-Commands-10#entry-api-uo-getdistance) · [한국어](KO-UO-Commands-10#entry-api-uo-getdistance)

<a name="entry-api-uo-getdistance-uogetdistance"></a>
## UO.GetDistance

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getdistance-firme-c"></a>
### Firme C

```csharp
int UO.GetDistance(object? id);
int UO.GetDistance(object? x, object? y);
int UO.GetDistance(object? id1, object? x2, object? y2);
int UO.GetDistance(object? x1, object? y1, object? x2, object? y2);
```

Misura la distanza nelle celle in base alle differenze X/Y massime. Questa è una stima geometrica senza pathfinding.

<a name="entry-api-uo-getdistance-parametri"></a>
### Parametri

- `id` — Un argomento: serial o l'alias dell'oggetto caricato, la distanza alla quale vuoi arrivare.
- `x` — Due argomenti: destinazione mondiale. L'inizio è GetX(self), GetY(self).
- `y` — Due argomenti: destinazione mondiale. L'inizio è GetX(self), GetY(self).
- `id1` - Nella forma a tre argomenti - serial/alias dell'oggetto le cui coordinate fungono da origine.
- `x1` — Nella forma a quattro argomenti, le coordinate dell'origine. Nessun oggetto è necessario per questo modulo.
- `y1` — Nella forma a quattro argomenti, le coordinate dell'origine. Nessun oggetto è necessario per questo modulo.
- `x2` — Nei moduli con tre/quattro argomenti, le coordinate finali. Non confonderli con serial del secondo oggetto.
- `y2` — Nei moduli con tre/quattro argomenti, le coordinate finali. Non confonderli con serial del secondo oggetto.

<a name="entry-api-uo-getdistance-valore-restituito"></a>
### Valore restituito

int - max(abs(x2-x1), abs(y2-y1)): orizzontale, verticale e diagonale rispetto a una cella adiacente hanno una distanza 1. L'altezza Z e gli ostacoli non vengono presi in considerazione. Per l'incognita serial, la forma ad un argomento restituisce 0; per un oggetto esistente in assenza di un carattere - 65535. Per id1 sconosciuto, la forma a tre argomenti utilizza (0,0), quindi controlla prima Exists(id1).

<a name="entry-api-uo-getdistance-comportamento"></a>
### Comportamento

- La forma a oggetto singolo utilizza l'attuale centro del raggio World.RangeSize e l'ultima posizione nella coda dei passi del mob in movimento. Durante il movimento, il risultato può differire dal calcolo tramite GetX/GetY.
- I moduli delle coordinate funzionano con i numeri passati. Per le coordinate del gioco, utilizzare l'intervallo 0..65535; i valori int estremi e l'overflow della differenza non sono coordinate supportate.
- La squadra non promette che l'obiettivo sarà raggiungibile. Per muoverti, hai bisogno di MoveXY e controllarne il risultato; i muri possono allungare il percorso vero e proprio.

<a name="entry-api-uo-getdistance-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getdistance-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetDistance("lasttarget");
UO.Print("GetDistance: " + Convert.ToString(result));
```

<a name="entry-api-uo-getdistance-1-controlla-lintervallo-fino-al-target-script-diretto"></a>
#### 1. Controlla l'intervallo fino al target: script diretto

**Parametri e flusso di esecuzione:**

- l'obiettivo è serial, non type. Il controllo Exists impedisce che lo zero di un oggetto sconosciuto venga scambiato per un bersaglio vicino.
- distance<=2 controlla la distanza X/Y. Visibilità e passabilità vengono controllate separatamente.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getdistance-2-distanza-tra-due-punti---funzione-dello-script"></a>
#### 2. Distanza tra due punti - funzione dello script

**Parametri e flusso di esecuzione:**

- x1=100, y1=200, x2=103, y2=204. Le differenze sono 3 e 4.
- Il risultato è 4, non 7 e non l'euclideo 5.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

<a name="entry-api-uo-getdistance-3-inizia-da-un-oggetto-e-dal-tuo-personaggio---classe-script"></a>
#### 3. Inizia da un oggetto e dal tuo personaggio - classe script

**Parametri e flusso di esecuzione:**

- I due argomenti x/y utilizzano la posizione corrente di self. I tre argomenti id1/x2/y2 consentono di specificare esplicitamente l'oggetto iniziale.
- A una posizione costante, entrambe le quantità sono uguali a 3. Le coordinate devono rimanere entro i confini della mappa.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getdistance-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getdistance-uogetdistanceid--uogetdistanceany"></a>
#### `UO.GetDistance(id)` — `UO.GetDistance(Any)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-56dd19f7eb9ad0df).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

<a name="entry-api-uo-getdistance-uogetdistanceid--uogetdistanceinteger"></a>
#### `UO.GetDistance(id)` — `UO.GetDistance(Integer)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-2#helper-2a64e54479f50ccb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```

<a name="entry-api-uo-getdistance-uogetdistanceid--uogetdistancestring"></a>
#### `UO.GetDistance(id)` — `UO.GetDistance(String)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-A#helper-a277787ed3cf56a0).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-2#helper-2a64e54479f50ccb): `GetDistance(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(string id) => GetDistance(GetObject(id));
```

<a name="entry-api-uo-getdistance-uogetdistancex-y--uogetdistanceintegerinteger"></a>
#### `UO.GetDistance(x, y)` — `UO.GetDistance(Integer,Integer)`

**Parametri:** `x` (Integer), `y` (Integer)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-0#helper-04a2b27154ce40ba).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

<a name="entry-api-uo-getdistance-uogetdistanceid1-x2-y2--uogetdistanceanyanyany"></a>
#### `UO.GetDistance(id1, x2, y2)` — `UO.GetDistance(Any,Any,Any)`

**Parametri:** `id1` (Any), `x2` (Any), `y2` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-4#helper-46bac35298d35e8b).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(obj1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(obj1)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)

        {

            var obj1 = GetObject(id1);

            int x1 = bridge.GetX(obj1);

            int y1 = bridge.GetY(obj1);



            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));

        }
```

<a name="entry-api-uo-getdistance-uogetdistancex1-y1-x2-y2--uogetdistanceintegerintegerintegerinteger"></a>
#### `UO.GetDistance(x1, y1, x2, y2)` — `UO.GetDistance(Integer,Integer,Integer,Integer)`

**Parametri:** `x1` (Integer), `y1` (Integer), `x2` (Integer), `y2` (Integer)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-8#helper-8ed60f2ac11541bb).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x1, int y1, int x2, int y2)

        {

            int dx = Math.Abs(x1 - x2);

            int dy = Math.Abs(y1 - y2);



            return Math.Max(dx, dy);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-geteasyuo"></a>

[Українська](UO-Commands-11#entry-api-uo-geteasyuo) · [Русский](RU-UO-Commands-11#entry-api-uo-geteasyuo) · [English](EN-UO-Commands-09#entry-api-uo-geteasyuo) · [Deutsch](DE-UO-Commands-09#entry-api-uo-geteasyuo) · [Français](FR-UO-Commands-10#entry-api-uo-geteasyuo) · [Italiano](IT-UO-Commands-09#entry-api-uo-geteasyuo) · [Español](ES-UO-Commands-09#entry-api-uo-geteasyuo) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-geteasyuo) · [日本語](JA-UO-Commands-10#entry-api-uo-geteasyuo) · [한국어](KO-UO-Commands-10#entry-api-uo-geteasyuo)

<a name="entry-api-uo-geteasyuo-uogeteasyuo"></a>
## UO.GetEasyUO

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-geteasyuo-firme-c"></a>
### Firme C

```csharp
string UO.GetEasyUO(object? number);
```

Legge una stringa dal registro Windows dell'utente EasyUO.

<a name="entry-api-uo-geteasyuo-parametri"></a>
### Parametri

- `number` è l'int/valore da convertire da NumberConversions.ToInt. Costituisce il valore del registro dei nomi decimali.

<a name="entry-api-uo-geteasyuo-valore-restituito"></a>
### Valore restituito

string — valore HKCU\Software\EasyUO\<numero>; se non è presente viene controllato il nome *<numero>. Se la chiave/valore è mancante o esterna a Windows, viene restituita una stringa vuota.

<a name="entry-api-uo-geteasyuo-comportamento"></a>
### Comportamento

- La lettura non crea una chiave né accede al mondo di gioco. L'interfaccia del registro legacy è diversa da GetGlobal. L'errore di accesso al registro di sistema potrebbe diffondersi; non c'è una presa separata nel bridge.

<a name="entry-api-uo-geteasyuo-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-geteasyuo-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="entry-api-uo-geteasyuo-1-leggi-la-voce-1---script-diretto"></a>
#### 1. Leggi la voce 1 - script diretto

**Parametri e flusso di esecuzione:**

- Il nome viene letto prima 1, poi *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="entry-api-uo-geteasyuo-2-controlla-il-risultato-vuoto---funzione-script"></a>
#### 2. Controlla il risultato vuoto - funzione script

**Parametri e flusso di esecuzione:**

- Una stringa vuota non può contenere alcun valore o contenere testo vuoto memorizzato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-geteasyuo-3-numero-salvato---classe-di-script"></a>
#### 3. Numero salvato - classe di script

**Parametri e flusso di esecuzione:**

- Il numero definisce il valore del registro, non il serial dell'oggetto.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-geteasyuo-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**Parametri:** `number` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](IT-Runtime-Helpers-2#helper-205e7a43f3e4400d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](IT-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getenergyresist"></a>

[Українська](UO-Commands-11#entry-api-uo-getenergyresist) · [Русский](RU-UO-Commands-11#entry-api-uo-getenergyresist) · [English](EN-UO-Commands-09#entry-api-uo-getenergyresist) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getenergyresist) · [Français](FR-UO-Commands-10#entry-api-uo-getenergyresist) · [Italiano](IT-UO-Commands-09#entry-api-uo-getenergyresist) · [Español](ES-UO-Commands-09#entry-api-uo-getenergyresist) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getenergyresist) · [日本語](JA-UO-Commands-10#entry-api-uo-getenergyresist) · [한국어](KO-UO-Commands-10#entry-api-uo-getenergyresist)

<a name="entry-api-uo-getenergyresist-uogetenergyresist"></a>
## UO.GetEnergyResist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getenergyresist-firme-c"></a>
### Firme C

```csharp
int UO.GetEnergyResist();
```

Legge il campo di resistenza del personaggio attuale: energia.

<a name="entry-api-uo-getenergyresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getenergyresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-getenergyresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.EnergyResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getenergyresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getenergyresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetEnergyResist();
UO.Print("GetEnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getenergyresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetEnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getenergyresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetEnergyResist();
    await Delay(500);
    var after = UO.GetEnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getenergyresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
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

        var value = UO.GetEnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getenergyresist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getenergyresist-uogetenergyresist--uogetenergyresist"></a>
#### `UO.GetEnergyResist()` — `UO.GetEnergyResist()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetEnergyResist]`](IT-Runtime-Helpers-0#helper-09d7118f6bce9dfb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](IT-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getequipment"></a>

[Українська](UO-Commands-11#entry-api-uo-getequipment) · [Русский](RU-UO-Commands-11#entry-api-uo-getequipment) · [English](EN-UO-Commands-09#entry-api-uo-getequipment) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getequipment) · [Français](FR-UO-Commands-10#entry-api-uo-getequipment) · [Italiano](IT-UO-Commands-09#entry-api-uo-getequipment) · [Español](ES-UO-Commands-09#entry-api-uo-getequipment) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getequipment) · [日本語](JA-UO-Commands-10#entry-api-uo-getequipment) · [한국어](KO-UO-Commands-10#entry-api-uo-getequipment)

<a name="entry-api-uo-getequipment-uogetequipment"></a>
## UO.GetEquipment

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getequipment-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetEquipment(object? id);
```

Legge l'elenco delle apparecchiature su livelli di oggetti diversi da zero.

<a name="entry-api-uo-getequipment-parametri"></a>
### Parametri

- `id` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type. Le righe my/backpack selezionano lo zaino. Seleziona solo il terreno esplicito 0, "0" o "ground". Un alias sconosciuto, uno zaino mancante, un ID negativo o un tipo di valore inappropriato risultano in un array vuoto.

<a name="entry-api-uo-getequipment-valore-restituito"></a>
### Valore restituito

Array<int> - serial di ciascun elemento il cui contenitore è ID e il livello non è uguale a Non valido. Per ground/0 viene restituito un Array vuoto. Senza voci, viene restituito un Array vuoto. L'elenco contiene ID, non type e nessun livello.

<a name="entry-api-uo-getequipment-comportamento"></a>
### Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Non è previsto l'attraversamento ricorsivo di sacchetti annidati, l'ordinamento della distanza, il filtro Ignore o FindDistance/FindVertical. La normale istantanea FindType rimane invariata.
- GetEquipment(self) include lo zaino e altri strati noti diversi da zero; Il semplice fatto di uno strato non significa che si indossa un'arma o un'armatura. GetContent(self) può includere equipaggiamento perché il suo genitore è un personaggio.

<a name="entry-api-uo-getequipment-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getequipment-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetEquipment("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getequipment-1-ottieni-la-dimensione-dellelenco-script-diretto"></a>
#### 1. Ottieni la dimensione dell'elenco: script diretto

**Parametri e flusso di esecuzione:**

- ID="self" - vengono selezionati il ​​personaggio corrente, i suoi oggetti diretti con un Livello diverso da zero.
- Lunghezza - numero di record/ID. Questo non è l'importo dell'importo in pile. L'elenco vuoto dà 0.

```csharp
var items = UO.GetEquipment("self");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getequipment-2-attraversa-tutto-trovato-id---funzione-script"></a>
#### 2. Attraversa tutto trovato ID - funzione script

**Parametri e flusso di esecuzione:**

- ID="self" - vengono selezionati il ​​personaggio corrente, i suoi oggetti diretti con un Livello diverso da zero.
- elementi[i] — numerico serial. Hex viene utilizzato solo per l'output. Il ciclo non accede all'ultimo indice.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetEquipment("self");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getequipment-3-controlla-il-primo-record-prima-di-leggere---classe-di-script"></a>
#### 3. Controlla il primo record prima di leggere - Classe di script

**Parametri e flusso di esecuzione:**

- ID="self" - vengono selezionati il ​​personaggio corrente, i suoi oggetti diretti con un Livello diverso da zero.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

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
        var items = UO.GetEquipment("self");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getequipment-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getequipment-uogetequipmentid--uogetequipmentany"></a>
#### `UO.GetEquipment(id)` — `UO.GetEquipment(Any)`

**Parametri:** `id` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-ad0df7733ac8908e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](IT-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](IT-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfindedlist"></a>

[Українська](UO-Commands-11#entry-api-uo-getfindedlist) · [Русский](RU-UO-Commands-11#entry-api-uo-getfindedlist) · [English](EN-UO-Commands-09#entry-api-uo-getfindedlist) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getfindedlist) · [Français](FR-UO-Commands-10#entry-api-uo-getfindedlist) · [Italiano](IT-UO-Commands-09#entry-api-uo-getfindedlist) · [Español](ES-UO-Commands-09#entry-api-uo-getfindedlist) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getfindedlist) · [日本語](JA-UO-Commands-10#entry-api-uo-getfindedlist) · [한국어](KO-UO-Commands-10#entry-api-uo-getfindedlist)

<a name="entry-api-uo-getfindedlist-uogetfindedlist"></a>
## UO.GetFindedList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getfindedlist-firme-c"></a>
### Firme C

```csharp
dynamic UO.GetFindedList(object? userList);
```

Crea una copia della lista ID dell'ultima ricerca normale.

<a name="entry-api-uo-getfindedlist-parametri"></a>
### Parametri

- `userList` — Argomento di compatibilità richiesto. Nell'implementazione corrente non viene popolato né modificato: l'elenco viene restituito come risultato del comando. Puoi superare 0. Per una forma senza argomenti, utilizzare GetFoundItems.

<a name="entry-api-uo-getfindedlist-valore-restituito"></a>
### Valore restituito

Array<int> è un array separato serial/ID nell'ultimo ordine di ricerca. Un Array vuoto se non ci sono corrispondenze. Non contiene graphic, hue o Importo. La modifica dell'array restituito non modifica l'elenco di ricerca salvato.

<a name="entry-api-uo-getfindedlist-comportamento"></a>
### Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea.
- Una nuova ricerca senza corrispondenze cancella FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

<a name="entry-api-uo-getfindedlist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getfindedlist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getfindedlist-1-ottieni-la-dimensione-dellelenco-script-diretto"></a>
#### 1. Ottieni la dimensione dell'elenco: script diretto

**Parametri e flusso di esecuzione:**

- Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
- Lunghezza - numero di record/ID. Questo non è l'importo dell'importo in pile. L'elenco vuoto dà 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getfindedlist-2-attraversa-tutto-trovato-id---funzione-script"></a>
#### 2. Attraversa tutto trovato ID - funzione script

**Parametri e flusso di esecuzione:**

- Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
- elementi[i] — numerico serial. Hex viene utilizzato solo per l'output. Il ciclo non accede all'ultimo indice.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfindedlist-3-controlla-il-primo-record-prima-di-leggere---classe-di-script"></a>
#### 3. Controlla il primo record prima di leggere - Classe di script

**Parametri e flusso di esecuzione:**

- Il solito FindType per l'oro nello zaino è già pronto. UserList=0 non è un parametro di uscita.
- Vengono controllate due cose diverse: il record nell'istantanea e l'esistenza dell'oggetto adesso. L'ordine senza una cernita esplicita non significa vicinanza.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfindedlist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getfindedlist-uogetfindedlistuserlist--uogetfindedlistany"></a>
#### `UO.GetFindedList(userList)` — `UO.GetFindedList(Any)`

**Parametri:** `userList` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-3#helper-32658dbfd60faba1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](IT-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfireresist"></a>

[Українська](UO-Commands-11#entry-api-uo-getfireresist) · [Русский](RU-UO-Commands-11#entry-api-uo-getfireresist) · [English](EN-UO-Commands-09#entry-api-uo-getfireresist) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getfireresist) · [Français](FR-UO-Commands-10#entry-api-uo-getfireresist) · [Italiano](IT-UO-Commands-09#entry-api-uo-getfireresist) · [Español](ES-UO-Commands-09#entry-api-uo-getfireresist) · [繁體中文](ZH-TW-UO-Commands-08#entry-api-uo-getfireresist) · [日本語](JA-UO-Commands-10#entry-api-uo-getfireresist) · [한국어](KO-UO-Commands-10#entry-api-uo-getfireresist)

<a name="entry-api-uo-getfireresist-uogetfireresist"></a>
## UO.GetFireResist

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getfireresist-firme-c"></a>
### Firme C

```csharp
int UO.GetFireResist();
```

Legge il campo di resistenza del personaggio attuale: fuoco.

<a name="entry-api-uo-getfireresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getfireresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-getfireresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FireResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getfireresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getfireresist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFireResist();
UO.Print("GetFireResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfireresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.GetFireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getfireresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetFireResist();
    await Delay(500);
    var after = UO.GetFireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getfireresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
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

        var value = UO.GetFireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfireresist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getfireresist-uogetfireresist--uogetfireresist"></a>
#### `UO.GetFireResist()` — `UO.GetFireResist()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFireResist]`](IT-Runtime-Helpers-B#helper-bb89b2640c01fb68).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](IT-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getflags"></a>

[Українська](UO-Commands-11#entry-api-uo-getflags) · [Русский](RU-UO-Commands-11#entry-api-uo-getflags) · [English](EN-UO-Commands-09#entry-api-uo-getflags) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getflags) · [Français](FR-UO-Commands-10#entry-api-uo-getflags) · [Italiano](IT-UO-Commands-09#entry-api-uo-getflags) · [Español](ES-UO-Commands-09#entry-api-uo-getflags) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getflags) · [日本語](JA-UO-Commands-10#entry-api-uo-getflags) · [한국어](KO-UO-Commands-10#entry-api-uo-getflags)

<a name="entry-api-uo-getflags-uogetflags"></a>
## UO.GetFlags

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getflags-firme-c"></a>
### Firme C

```csharp
int UO.GetFlags(object? id);
```

Legge la maschera di bit Entity.Flags da un oggetto noto locale.

<a name="entry-api-uo-getflags-parametri"></a>
### Parametri

- `id` — Numero seriale dell'oggetto o nome supportato di self/backpack/lasttarget/oggetto salvato; le stringhe numeriche e le stringhe 0x vengono risolte dal runtime.

<a name="entry-api-uo-getflags-valore-restituito"></a>
### Valore restituito

int - Entity.Flags originale. L'entità sconosciuta/mancante restituisce 0; è una maschera, non un risultato logico.

<a name="entry-api-uo-getflags-comportamento"></a>
### Comportamento

- GetObject risolve il collegamento, quindi bridge.World.Get legge Entity.Flags nel flusso del gioco. Un valore nullo potrebbe significare un oggetto senza flag o senza modello; Exists separates these cases. The command does not request a status update.

<a name="entry-api-uo-getflags-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getflags-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFlags("self");
UO.Print("GetFlags: " + Convert.ToString(result));
```

<a name="entry-api-uo-getflags-1-segnala-te-stesso-script-diretto"></a>
#### 1. Segnala te stesso: script diretto

**Parametri e flusso di esecuzione:**

- Viene visualizzata la maschera del carattere corrente.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

<a name="entry-api-uo-getflags-2-flag-di-destinazione-noti---funzionalità-script"></a>
#### 2. Flag di destinazione noti - Funzionalità script

**Parametri e flusso di esecuzione:**

- Il test Exists distingue il modello mancante.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getflags-3-manca-serial---classe-di-script"></a>
#### 3. Manca serial - classe di script

**Parametri e flusso di esecuzione:**

- Un serial nullo di solito non corrisponde a un'entità e restituisce 0.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getflags-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getflags-uogetflagsid--uogetflagsany"></a>
#### `UO.GetFlags(id)` — `UO.GetFlags(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFlags`](IT-Runtime-Helpers-3#helper-3927ec42cdd5cad2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`](IT-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce): `bridge.GetFlags(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getflying"></a>

[Українська](UO-Commands-11#entry-api-uo-getflying) · [Русский](RU-UO-Commands-11#entry-api-uo-getflying) · [English](EN-UO-Commands-09#entry-api-uo-getflying) · [Deutsch](DE-UO-Commands-09#entry-api-uo-getflying) · [Français](FR-UO-Commands-10#entry-api-uo-getflying) · [Italiano](IT-UO-Commands-09#entry-api-uo-getflying) · [Español](ES-UO-Commands-09#entry-api-uo-getflying) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getflying) · [日本語](JA-UO-Commands-10#entry-api-uo-getflying) · [한국어](KO-UO-Commands-10#entry-api-uo-getflying)

<a name="entry-api-uo-getflying-uogetflying"></a>
## UO.GetFlying

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getflying-firme-c"></a>
### Firme C

```csharp
int UO.GetFlying();
int UO.GetFlying(object? value);
```

Controlla se il personaggio sta attualmente volando. Questo di solito è necessario per Gargoyle: ad esempio prima di iniziare una rotta o prima di richiedere l'abilitazione di un volo. Risponde alla domanda "il mio personaggio sta volando adesso?" senza discussione. Il comando legge solo lo stato: non abilita il volo, l'atterraggio o il movimento del personaggio.

<a name="entry-api-uo-getflying-parametri"></a>
### Parametri

- `value` - Carattere serial opzionale: numero, stringa esadecimale, self, lasttarget o nome memorizzato tramite UO.AddObject. Senza discussione, il tuo personaggio viene utilizzato. Questo è ID dello specifico mobile, non graphic/type e non la coordinata di Z. Un nome sconosciuto, mancante/rimosso mobile o un elemento dà 0.

<a name="entry-api-uo-getflying-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsFlying, 0 non ha flag o mobile manca. L'altitudine Z di per sé non significa volo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-getflying-comportamento"></a>
### Comportamento

- La principale applicazione di gioco è il volo di Gargoyle. Il getter però non controlla la corsa: in questo client legge il bit 0x04 del mobile con versione del protocollo 7.0.0.0 e successive. Sul vecchio protocollo restituisce 0. Stare su un tetto, la Z alta, le animazioni delle ali o la stessa corsa dei Gargoyle non sono prova che il volo sia abilitato.
- C'è un UO.ToggleFly() separato per cambiare stato: invia una richiesta di commutazione anziché un comando di "accensione". Se stai già volando, una chiamata ripetuta richiede l'atterraggio. Il server potrebbe non funzionare; dopo la richiesta, leggere nuovamente Flying con un'attesa limitata. false è possibile anche senza personaggi/dati disponibili, quindi controlla Connected prima di giocare.
- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="entry-api-uo-getflying-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getflying-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFlying();
UO.Print("GetFlying: " + Convert.ToString(result));
```

<a name="entry-api-uo-getflying-1-controlla-la-modalità-prima-della-successiva-istruzione-di-script-script-diretto"></a>
#### 1. Controlla la modalità prima della successiva istruzione di script: script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote indicano self. true è uguale a 1, false è uguale a 0; se UO.Flying() { ... } è accettabile. Questo esempio non cambia nulla.

```csharp
var active = UO.GetFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getflying-2-controlla-il-carattere-precedentemente-selezionato---la-funzione-dello-script"></a>
#### 2. Controlla il carattere precedentemente selezionato - la funzione dello script

**Parametri e flusso di esecuzione:**

- ReadState(obj) prende serial/alias e restituisce lo stato. La definizione completa è riportata di seguito; l'assenza di un oggetto viene gestita prima della lettura. Anche il carattere di qualcun altro viene controllato rispetto ai dati già ricevuti dal client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.GetFlying(obj);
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

<a name="entry-api-uo-getflying-3-richiedi-un-volo-una-volta-e-attendi-il-risultato-lezione-di-scenario"></a>
#### 3. Richiedi un volo una volta e attendi il risultato: lezione di scenario

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.GetFlying()))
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

            if (Truth(UO.GetFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.GetFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getflying-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getflying-uogetflying--uogetflying"></a>
#### `UO.GetFlying()` — `UO.GetFlying()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`](IT-Runtime-Helpers-7#helper-7f5e154982b75158).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-8#helper-8994a76aa8e65e79).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getflying-uogetflyingvalue--uogetflyingany"></a>
#### `UO.GetFlying(value)` — `UO.GetFlying(Any)`

**Parametri:** `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`](IT-Runtime-Helpers-7#helper-7f5e154982b75158).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-A#helper-a38e6e48f17ea8cb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfollowers"></a>

[Українська](UO-Commands-11#entry-api-uo-getfollowers) · [Русский](RU-UO-Commands-11#entry-api-uo-getfollowers) · [English](EN-UO-Commands-09#entry-api-uo-getfollowers) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfollowers) · [Français](FR-UO-Commands-10#entry-api-uo-getfollowers) · [Italiano](IT-UO-Commands-09#entry-api-uo-getfollowers) · [Español](ES-UO-Commands-09#entry-api-uo-getfollowers) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfollowers) · [日本語](JA-UO-Commands-10#entry-api-uo-getfollowers) · [한국어](KO-UO-Commands-10#entry-api-uo-getfollowers)

<a name="entry-api-uo-getfollowers-uogetfollowers"></a>
## UO.GetFollowers

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getfollowers-firme-c"></a>
### Firme C

```csharp
int UO.GetFollowers();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot di controllo degli animali domestici occupati.

<a name="entry-api-uo-getfollowers-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getfollowers-valore-restituito"></a>
### Valore restituito

int - slot di controllo animali occupati, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="entry-api-uo-getfollowers-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Followers se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsCurrent/Followers segnala gli slot di controllo occupati dal suo stato type >= 3. Un animale domestico può occupare più slot; Le regole per le creature evocate e addomesticate sono stabilite dal server. Questo non è il numero di mobile visibili, non l'elenco degli animali domestici ID e non il numero di animali nelle vicinanze.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="entry-api-uo-getfollowers-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getfollowers-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFollowers();
UO.Print("GetFollowers: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfollowers-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.GetFollowers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfollowers-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetFollowers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfollowers-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
#### 3. Controllo di riutilizzo per creature con costi diversi - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanAddFollower è un helper utente completamente dichiarato, non un nuovo comando UO. Restituisce 1/true se c'è un limite di cache sufficiente, altrimenti 0/false. Il parametro extraSlots è il costo della creatura che viene AGGIUNTA, non il suo type/ID. 2 - esempio; La funzione non doma né evoca. Il controllo deve essere ripetuto immediatamente prima dell'azione.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetFollowers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfollowers-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getfollowers-uogetfollowers--uogetfollowers"></a>
#### `UO.GetFollowers()` — `UO.GetFollowers()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`](IT-Runtime-Helpers-8#helper-80b49df5e3c4b298).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfollowersmax"></a>

[Українська](UO-Commands-11#entry-api-uo-getfollowersmax) · [Русский](RU-UO-Commands-12#entry-api-uo-getfollowersmax) · [English](EN-UO-Commands-09#entry-api-uo-getfollowersmax) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfollowersmax) · [Français](FR-UO-Commands-10#entry-api-uo-getfollowersmax) · [Italiano](IT-UO-Commands-09#entry-api-uo-getfollowersmax) · [Español](ES-UO-Commands-10#entry-api-uo-getfollowersmax) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfollowersmax) · [日本語](JA-UO-Commands-10#entry-api-uo-getfollowersmax) · [한국어](KO-UO-Commands-10#entry-api-uo-getfollowersmax)

<a name="entry-api-uo-getfollowersmax-uogetfollowersmax"></a>
## UO.GetFollowersMax

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-getfollowersmax-firme-c"></a>
### Firme C

```csharp
int UO.GetFollowersMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

<a name="entry-api-uo-getfollowersmax-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-getfollowersmax-valore-restituito"></a>
### Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="entry-api-uo-getfollowersmax-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="entry-api-uo-getfollowersmax-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-getfollowersmax-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFollowersMax();
UO.Print("GetFollowersMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfollowersmax-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfollowersmax-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfollowersmax-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
#### 3. Controllo di riutilizzo per creature con costi diversi - classe dello scenario

**Parametri e flusso di esecuzione:**

- CanAddFollower è un helper utente completamente dichiarato, non un nuovo comando UO. Restituisce 1/true se c'è un limite di cache sufficiente, altrimenti 0/false. Il parametro extraSlots è il costo della creatura che viene AGGIUNTA, non il suo type/ID. 2 - esempio; La funzione non doma né evoca. Il controllo deve essere ripetuto immediatamente prima dell'azione.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfollowersmax-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-getfollowersmax-uogetfollowersmax--uogetfollowersmax"></a>
#### `UO.GetFollowersMax()` — `UO.GetFollowersMax()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`](IT-Runtime-Helpers-6#helper-65f249dc3519389d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


