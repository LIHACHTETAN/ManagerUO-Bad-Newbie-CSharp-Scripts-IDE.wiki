[Українська](UO-Topic-items-Part-2) · [Русский](RU-UO-Topic-items-Part-2) · [English](EN-UO-Topic-items-Part-2) · [Deutsch](DE-UO-Topic-items-Part-2) · [Français](FR-UO-Topic-items-Part-2) · [Italiano](IT-UO-Topic-items-Part-2) · [Español](ES-UO-Topic-items-Part-2) · [繁體中文](ZH-TW-UO-Topic-items-Part-2) · [日本語](JA-UO-Topic-items-Part-2) · [한국어](KO-UO-Topic-items-Part-2)

# Oggetti — 2

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Parti del riferimento

[1](IT-UO-Topic-items) · [2](IT-UO-Topic-items-Part-2)

## Riferimento completo dei comandi

---

<a name="uo-moveitem"></a>
## UO.MoveItem

[Українська](UO-Topic-items-Part-2#uo-moveitem) · [Русский](RU-UO-Topic-items-Part-2#uo-moveitem) · [English](EN-UO-Topic-items-Part-2#uo-moveitem) · [Deutsch](DE-UO-Topic-items-Part-2#uo-moveitem) · [Français](FR-UO-Topic-items-Part-2#uo-moveitem) · [Italiano](IT-UO-Topic-items-Part-2#uo-moveitem) · [Español](ES-UO-Topic-items-Part-2#uo-moveitem) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-moveitem) · [日本語](JA-UO-Topic-items-Part-2#uo-moveitem) · [한국어](KO-UO-Topic-items-Part-2#uo-moveitem)

<a name="uo-moveitem-firme-c"></a>
### Firme C#

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

Trasporta un oggetto/pila specifico tramite serial: catturato e lasciato cadere in un contenitore o a terra.

<a name="uo-moveitem-parametri"></a>
### Parametri

- `id` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `item` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `amount` — Numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. L'impostazione predefinita è 0.
- `targetContainer` — Seriale del contenitore o nome del set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza di esso uno zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground or 0 explicitly selects land; -1—the same backpack selector. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `container` — Seriale del contenitore o nome del set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza di esso uno zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground or 0 explicitly selects land; -1—the same backpack selector. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `x` — Con un contenitore — X nel gump, predefinito 65535 (automatico). Quando sei a terra: mondo X, personaggio predefinito X.
- `y` — Y nel gump o nel mondo Y; il valore predefinito è 65535 per il contenitore o il carattere Y per il terreno.
- `z` — Altezza, per impostazione predefinita 0 in un contenitore o Z di un personaggio a terra.
- `timeout` — Settimo argomento: attesa massima in ms, default 1000; un valore negativo è equivalente a 0. Utilizzato solo con l'ottavo waitConfirmation=true.
- `waitConfirmation` — Ottavo argomento: true/1 include l'aspettativa di un cambiamento osservato nel mondo; false/0 (predefinito) restituisce il risultato dell'invio di una richiesta.

<a name="uo-moveitem-valore-restituito"></a>
### Valore restituito

int 1: il client ha accettato la richiesta di acquisizione e ripristino; 0—Non è stato possibile completare la richiesta. Quando waitConfirmation=true è inoltre necessario un cambiamento osservabile nel contenitore/coordinate o una diminuzione nello stack originale. Questo non è il serial del nuovo stack e non il numero di elementi trasferiti. Il server potrebbe rifiutarsi di funzionare.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-moveitem-comportamento"></a>
### Comportamento

- Sono supportate tutte le lunghezze degli argomenti da 1 a 8. Dato x, è possibile omettere y/z: per essi vengono utilizzati i valori predefiniti descritti.
- Il nome di destinazione noto viene risolto prima dell'acquisizione. Per terra, utilizzare ground/0 esplicitamente; un errore di battitura nel nome non dovrebbe gettare l'oggetto sul pavimento.
- L'oggetto può trovarsi in un baule, in una borsa o in uno zaino: ground imposta la destinazione a terra, indipendentemente dal contenitore originale. Il primo argomento specifica il serial dell'oggetto stesso, non il baule o type. La squadra esegue il contrasto da sola; Non è necessario afferrare prima l'oggetto con il mouse.
- Quando DropCheckCoord è acceso, lo scarico a terra oltre le due celle viene rifiutato. Il server controlla inoltre la disponibilità di spazio. X/Y sono celle della mappa, non pixel Gump; Z: altezza della superficie selezionata, incluso il negativo. Per un contenitore, X/Y indica ancora la posizione all'interno del suo gump.
- In attesa di conferma utilizza lo stato del mondo del cliente: per una pila parziale - una diminuzione della quantità, per l'intero - un contenitore, per il terreno un altro X/Y/Z. All'interno del contenitore, la posizione esatta della gomma non è confermata da questa aspettativa; la scomparsa/l'unione di stack può complicare la verifica.
- Questa non è una conferma di una transazione separata ID. Se l'oggetto era già nello stesso contenitore, la corrispondenza del contenitore non dimostra una nuova mossa all'interno del gump.

<a name="uo-moveitem-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moveitem-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="uo-moveitem-1-lintero-oggetto-nello-zaino-è-una-sceneggiatura-diretta"></a>
#### 1. L'intero oggetto nello zaino è una sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- bottino - nome AddObject; manca l'importo ed è pari a 0, la destinazione è lo zaino.
- Viene trasferito un elemento/pila, non tutti gli elementi di un determinato tipo.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="uo-moveitem-2-parte-dello-stack-in-una-posizione-specifica-del-baule---funzione-dello-script"></a>
#### 2. Parte dello stack in una posizione specifica del baule - funzione dello script

**Parametri e flusso di esecuzione:**

- quantità=10 unità di una pila, chest è il nome del contenitore, x/y=60/70 all'interno del gump, z=0.
- La quantità non ha il valore "dieci pile" adottato da MassMove.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="uo-moveitem-3-la-terra-sotto-il-personaggio-è-una-classe-di-scenario"></a>
#### 3. La terra sotto il personaggio è una classe di scenario

**Parametri e flusso di esecuzione:**

- ground seleziona esplicitamente il terreno; X/Y/Z mancanti sono presi dal carattere.
- Per un altro punto, passa le sue coordinate mondiali, tenendo conto della distanza e di DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="uo-moveitem-4-dal-petto-alla-terra-accanto-al-personaggio-sceneggiatura-diretta"></a>
#### 4. Dal petto alla terra accanto al personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ground_item - salvato serial dell'oggetto selezionato in uno scrigno aperto. Il baule originale non viene passato come parametro separato. amount=0 prende l'intero stack; ad esempio, 10 richiederà fino a dieci unità di questo stack.
- ground seleziona chiaramente il terreno. x/y — coordinate assolute della cella una cella lungo X dal carattere; z è preso dal carattere ed è adatto se la superficie adiacente è alla stessa altezza. Su una scala, un tavolo o un altro pavimento, impostare l'effettivo Z della superficie desiderata.
- sent=1 significa inviare una richiesta da parte del client; senza l'ottavo parametro non è prevista la conferma del server. Il valore 0 significa che la richiesta non è riuscita. Questo è il flag numerico int 1/0: check sent != 0 oppure sent == 0; il confronto con bool non è valido.
- Per resettarsi direttamente ai tuoi piedi è sufficiente UO.MoveItem('ground_item', 0, 'ground'): tutte e tre le coordinate verranno prese dal personaggio. Per posizionarlo all'interno di uno scrigno, invece di ground, specifica serial/il nome dello scrigno e le coordinate del suo gump.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitem-5-richiedi-conferma-osservabile---funzione-script"></a>
#### 5. Richiedi conferma osservabile - Funzione script

**Parametri e flusso di esecuzione:**

- timeout=1500 ms viene utilizzato perché waitConfirmation=true. x/y=-1 — posizionamento automatico.
- 0 può indicare un timeout per una richiesta che è già stata inviata. Non ripetere il trasferimento alla cieca; Si prega di verificare prima le condizioni attuali dell'articolo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveitem-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**Parametri:** `id` (Any), `amount` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**Parametri:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**Parametri:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](Runtime-Helpers-B.md#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](IT-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveitems"></a>
## UO.MoveItems

[Українська](UO-Topic-items-Part-2#uo-moveitems) · [Русский](RU-UO-Topic-items-Part-2#uo-moveitems) · [English](EN-UO-Topic-items-Part-2#uo-moveitems) · [Deutsch](DE-UO-Topic-items-Part-2#uo-moveitems) · [Français](FR-UO-Topic-items-Part-2#uo-moveitems) · [Italiano](IT-UO-Topic-items-Part-2#uo-moveitems) · [Español](ES-UO-Topic-items-Part-2#uo-moveitems) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-moveitems) · [日本語](JA-UO-Topic-items-Part-2#uo-moveitems) · [한국어](KO-UO-Topic-items-Part-2#uo-moveitems)

<a name="uo-moveitems-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra. Gli elementi sono selezionati da graphic e hue; ogni stack viene trasferito interamente. Si tratta di trasportare oggetti, non di camminare con il personaggio o di attivare interattivamente MassMove.

<a name="uo-moveitems-parametri"></a>
### Parametri

- `container` — Numero seriale del contenitore di origine, ad esempio backpack, "backpack", nome AddObject o esadecimale-ID. Il contenuto deve essere già scaricato. 0 non è una fonte valida; ground non seleziona le cose intorno al personaggio. Per uno zaino, usa backpack anziché self.
- `itemsType` - Elemento grafico, ad esempio 0x0EED - oro. Non le cose ID e non il corpo mobile. Numero negativo o 0xFFFF - tutti i tipi. La maschera array/tipo non è accettata.
- `itemsColor` — Tonalità delle cose. -1 (o altro numero negativo) e 0xFFFF - qualsiasi; 0 - solo hue 0. Non serial e non notorietà.
- `moveIntoID` — Seriale del contenitore di destinazione o alias dell'oggetto. Per il tuo zaino - backpack. Per la terra - il numero 0 (anche ground/"ground"/UO.Ground()). La fonte e la destinazione devono essere diverse. -1 non è l'abbreviazione di backpack in questo comando. Self - serial mobile invece di sostituire automaticamente il suo zaino.
- `x` — Per un contenitore diverso da zero, la posizione ALL'INTERNO del suo gump; -1,-1 lascia il posizionamento al server. A terra - coordinate mondiali 0..65535, entrambe sono obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `y` — Per un contenitore diverso da zero, la posizione ALL'INTERNO del suo gump; -1,-1 lascia il posizionamento al server. A terra - coordinate mondiali 0..65535, entrambe sono obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `z` — Altezza del mondo quando steso a terra; utilizzare l'altitudine effettiva del sito (intervallo di protocollo -128..127). Nell'esempio del contenitore, indicare 0. Questo non è un indice del livello dell'attrezzatura.
- `delayMS` - Ritardo tra le richieste accettate in millisecondi. In realtà, max(GrabDelay, max(0, DelayMS)); c'è anche un'attesa dopo l'ultimo trasferimento inviato. 350 non significa elementi 350 e non garantisce la conferma in 350 ms.

<a name="uo-moveitems-valore-restituito"></a>
### Valore restituito

Registrazione object? in realtà restituisce int 1/true se viene accettata almeno una richiesta di trasferimento, altrimenti 0/false. Questo non è un numero di elementi o una garanzia che TUTTE le corrispondenze verranno trasferite. Controlla il contenuto dopo che il server ha risposto. Una cancellazione di emergenza interrompe la procedura e non è necessario restituire false.

<a name="uo-moveitems-comportamento"></a>
### Comportamento

- Sono richiesti tutti gli otto argomenti. Un elenco di figli diretti del contenitore originale viene creato una volta; Non esiste attraversamento ricorsivo. Una volta inclusa nell'elenco, la borsa viene spostata come un unico articolo insieme al suo contenuto, anziché essere disimballata.
- Prende l'intero stack attuale di ogni partita. Il limite al numero di articoli o unità non viene impostato da questo comando; per tali scenari vedere [UO.MassMove](IT-UO-Topic-items#uo-massmove). Ignore non viene utilizzato come filtro aggiuntivo per questo campione.
- Prima di ogni azione, ricontrolla che l'articolo sia ancora nel suo contenitore originale. Il divieto di annidare un contenitore in se stesso/discendente e l'indisponibilità dell'articolo potrebbero comportare un salto. Una coda non è una transazione: le azioni già inviate non vengono ripristinate.
- Se source=0, sorgente/destinazione identica o terra con X/Y negativi, restituisce 0 e segnala un errore. Il server determina la risoluzione, la portata, la capacità e il risultato finale. Non eseguire contemporaneamente altre operazioni con gli oggetti sollevati.

<a name="uo-moveitems-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-moveitems-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveitems-1-raccogli-loro-dal-forziere-selezionato-in-uno-zaino---sceneggiatura-diretta"></a>
#### 1. Raccogli l'oro dal forziere selezionato in uno zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0EED - type oro; - da 1 a ItemsColor - qualsiasi hue. -1,-1 dopo backpack è la posizione automatica nel gump, non a terra. 350 ms - il ritardo minimo desiderato, tenendo conto di GrabDelay. Tutte le pile d'oro diritte vengono prese intere.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moveitems-2-posiziona-le-bende-nella-posizione-specificata-della-gengiva-toracica---funzione-script"></a>
#### 2. Posiziona le bende nella posizione specificata della gengiva toracica - funzione script

**Parametri e flusso di esecuzione:**

- 0x0E21 - bende, non il corpo umano. backpack è la fonte, la destinazione è serial del baule. Tutte le partite sono dirette ad un punto 30,40; il server può unire gli stack o modificare la posizione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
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

<a name="uo-moveitems-3-posiziona-tutte-le-pile-diritte-del-type-selezionato-fianco-a-fianco-sul-terreno---classe-dello-scenario"></a>
#### 3. Posiziona tutte le pile diritte del type selezionato fianco a fianco sul terreno - classe dello scenario

**Parametri e flusso di esecuzione:**

- itemType specifica la tipologia, non la quantità; tutte le sue pile diritte vengono trasportate in uno zaino. X+1/Y/Z è un esempio di punto adiacente alla stessa altezza: per una pendenza/muro selezionare la coordinata corretta. Per la modalità mondiale è richiesta l'assegnazione 0. true indica solo una richiesta accettata, non uno zaino liberato.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveitems-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](IT-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-name"></a>
## UO.Name

[Українська](UO-Topic-items-Part-2#uo-name) · [Русский](RU-UO-Topic-items-Part-2#uo-name) · [English](EN-UO-Topic-items-Part-2#uo-name) · [Deutsch](DE-UO-Topic-items-Part-2#uo-name) · [Français](FR-UO-Topic-items-Part-2#uo-name) · [Italiano](IT-UO-Topic-items-Part-2#uo-name) · [Español](ES-UO-Topic-items-Part-2#uo-name) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-name) · [日本語](JA-UO-Topic-items-Part-2#uo-name) · [한국어](KO-UO-Topic-items-Part-2#uo-name)

<a name="uo-name-firme-c"></a>
### Firme C#

```csharp
string UO.Name();
```

Legge il nome del personaggio.

<a name="uo-name-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-name-valore-restituito"></a>
### Valore restituito

string è un nome noto al cliente. Una stringa vuota indica un valore vuoto/sconosciuto o nessun oggetto. Questo non è serial o un percorso del profilo. Il nome/titolo del gioco non è tradotto dalla lingua IDE.

<a name="uo-name-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-name-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-name-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="uo-name-1-mostra-testo-dopo-il-login---script-diretto"></a>
#### 1. Mostra testo dopo il login - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri: viene letto self.
- La stringa vuota viene gestita in modo esplicito; questo non è il testo "0".

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-name-2-aggiungi-testo-al-messaggio-di-registro---funzione-script"></a>
#### 2. Aggiungi testo al messaggio di registro - funzione script

**Parametri e flusso di esecuzione:**

- Il tuo carattere viene letto, il valore viene memorizzato come una linea.
- L'operatore + unisce le stringhe; Convert.ToString non è necessario per questo risultato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="uo-name-3-confronta-due-istantanee-classe-scenario"></a>
#### 3. Confronta due istantanee: classe scenario

**Parametri e flusso di esecuzione:**

- Entrambi i bandi si riferiscono a self; UO.Wait imposta la pausa 1000 ms.
- La differenza potrebbe significare aggiornare i dati o lasciare il mondo. L'esempio non modifica il nome o il titolo.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-name-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**Parametri:** Nessun parametro.

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](Runtime-Helpers-3.md#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](IT-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-picking"></a>
## UO.Picking

[Українська](UO-Topic-items-Part-2#uo-picking) · [Русский](RU-UO-Topic-items-Part-2#uo-picking) · [English](EN-UO-Topic-items-Part-2#uo-picking) · [Deutsch](DE-UO-Topic-items-Part-2#uo-picking) · [Français](FR-UO-Topic-items-Part-2#uo-picking) · [Italiano](IT-UO-Topic-items-Part-2#uo-picking) · [Español](ES-UO-Topic-items-Part-2#uo-picking) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-picking) · [日本語](JA-UO-Topic-items-Part-2#uo-picking) · [한국어](KO-UO-Topic-items-Part-2#uo-picking)

<a name="uo-picking-firme-c"></a>
### Firme C#

```csharp
int UO.Picking();
```

Controlla se il cursore del client è occupato da un oggetto prelevato.

<a name="uo-picking-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-picking-valore-restituito"></a>
### Valore restituito

int 1 - ItemHold.Set abilitato; 0 - non installato. Questo è uno stato del client, non ID o una conferma di consegna del server. Viene preso in considerazione un oggetto raccolto con il mouse o con un altro script.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-picking-comportamento"></a>
### Comportamento

- La lettura non solleva né lascia cadere un oggetto.
- Per il tuo trasferimento, controlla anche il risultato di Drag/DragItem; il cursore occupato di qualcun altro non significa che l'oggetto desiderato è stato preso con successo.

<a name="uo-picking-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-picking-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="uo-picking-1-mostra-stato---script-diretto"></a>
#### 1. Mostra stato - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Viene visualizzato 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="uo-picking-2-controllare-le-mani-occupate-prima-della-presa---funzione-script"></a>
#### 2. Controllare le mani occupate prima della presa - funzione script

**Parametri e flusso di esecuzione:**

- Un argomento Drag indica l'intero stack e timeout=0.
- Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti contemporaneamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-picking-3-attendi-il-cursore-libero-con-limite---classe-script"></a>
#### 3. Attendi il cursore libero con limite - classe script

**Parametri e flusso di esecuzione:**

- Il controllo viene ripetuto fino a venti volte con pause di 50 ms.
- Il comando non rilascia il cursore né annulla la mossa di qualcun altro.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-picking-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-picking-uopicking--uopicking"></a>
#### `UO.Picking()` — `UO.Picking()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Picking`](IT-Runtime-Helpers-7#helper-7252ce62bf60c66b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](IT-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-receiveobjectname"></a>
## UO.ReceiveObjectName

[Українська](UO-Topic-items-Part-2#uo-receiveobjectname) · [Русский](RU-UO-Topic-items-Part-2#uo-receiveobjectname) · [English](EN-UO-Topic-items-Part-2#uo-receiveobjectname) · [Deutsch](DE-UO-Topic-items-Part-2#uo-receiveobjectname) · [Français](FR-UO-Topic-items-Part-2#uo-receiveobjectname) · [Italiano](IT-UO-Topic-items-Part-2#uo-receiveobjectname) · [Español](ES-UO-Topic-items-Part-2#uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-receiveobjectname) · [日本語](JA-UO-Topic-items-Part-2#uo-receiveobjectname) · [한국어](KO-UO-Topic-items-Part-2#uo-receiveobjectname)

<a name="uo-receiveobjectname-firme-c"></a>
### Firme C#

```csharp
void UO.ReceiveObjectName(object? id);
void UO.ReceiveObjectName(object? id, object? timeout);
```

Richiede il nome di un oggetto con una richiesta con un solo clic.

<a name="uo-receiveobjectname-parametri"></a>
### Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `timeout` - Opzionale int, millisecondi; l'impostazione predefinita è 0. Un valore negativo non aggiunge anticipazione.

<a name="uo-receiveobjectname-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-receiveobjectname-comportamento"></a>
### Comportamento

- Bridge.ReceiveObjectName chiama Click(id), quindi attende fino a quando max(0,timeout) finché GetName(id) è vuoto; pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.
- Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa può significare timeout.

<a name="uo-receiveobjectname-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-receiveobjectname-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede il nome di un oggetto con una richiesta con un solo clic.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="uo-receiveobjectname-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.ReceiveObjectName chiama Click(id), quindi attende fino a quando max(0,timeout) finché GetName(id) è vuoto; pausa non superiore a 25 ms. Un nome già noto mette subito fine all'attesa.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-receiveobjectname-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Senza timeout, viene eseguito solo Click. Non esiste un nome di ritorno: leggi GetName separatamente; la fine dell'attesa può significare timeout.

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
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-receiveobjectname-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-receiveobjectname-uoreceiveobjectnameid--uoreceiveobjectnameany"></a>
#### `UO.ReceiveObjectName(id)` — `UO.ReceiveObjectName(Any)`

**Parametri:** `id` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](IT-Runtime-Helpers-C#helper-cd2f61ecfb215ff7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](IT-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```

<a name="uo-receiveobjectname-uoreceiveobjectnameid-timeout--uoreceiveobjectnameanyany"></a>
#### `UO.ReceiveObjectName(id, timeout)` — `UO.ReceiveObjectName(Any,Any)`

**Parametri:** `id` (Any), `timeout` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](IT-Runtime-Helpers-1#helper-13660913ea1708f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](IT-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksuse"></a>
## UO.TicksUse

[Українська](UO-Topic-items-Part-2#uo-ticksuse) · [Русский](RU-UO-Topic-items-Part-2#uo-ticksuse) · [English](EN-UO-Topic-items-Part-2#uo-ticksuse) · [Deutsch](DE-UO-Topic-items-Part-2#uo-ticksuse) · [Français](FR-UO-Topic-items-Part-2#uo-ticksuse) · [Italiano](IT-UO-Topic-items-Part-2#uo-ticksuse) · [Español](ES-UO-Topic-items-Part-2#uo-ticksuse) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-ticksuse) · [日本語](JA-UO-Topic-items-Part-2#uo-ticksuse) · [한국어](KO-UO-Topic-items-Part-2#uo-ticksuse)

<a name="uo-ticksuse-firme-c"></a>
### Firme C#

```csharp
int UO.TicksUse();
```

Legge il contrassegno salvato TicksUse.

<a name="uo-ticksuse-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-ticksuse-valore-restituito"></a>
### Valore restituito

int: indica UO.Timer in decimi di secondo dall'inizio del runtime. 0 - la boa non è stata ancora posizionata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

<a name="uo-ticksuse-comportamento"></a>
### Comportamento

- Restituisce il campo ticksUse. Viene aggiornato da UseObject; non si tratta di un'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
- UO.Timer() - il voto calcola l'età in decimi di secondo. I voti non vengono confrontati tra tempi di esecuzione diversi.

<a name="uo-ticksuse-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-ticksuse-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TicksUse();
UO.Print("TicksUse: " + Convert.ToString(result));
```

<a name="uo-ticksuse-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge il contrassegno salvato TicksUse.

```csharp
var stamp = UO.TicksUse();
UO.Print(stamp);
```

<a name="uo-ticksuse-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Restituisce il campo ticksUse. Viene aggiornato da UseObject; non si tratta di un'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksUse();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksuse-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Timer() - il voto calcola l'età in decimi di secondo. I voti non vengono confrontati tra tempi di esecuzione diversi.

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
        var before = UO.TicksUse();
        UO.Wait(250);
        var after = UO.TicksUse();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksuse-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-ticksuse-uoticksuse--uoticksuse"></a>
#### `UO.TicksUse()` — `UO.TicksUse()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksUse`](IT-Runtime-Helpers-8#helper-852f23a33a98af54).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TicksUse() => ticksUse;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updateobject"></a>
## UO.UpdateObject

[Українська](UO-Topic-items-Part-2#uo-updateobject) · [Русский](RU-UO-Topic-items-Part-2#uo-updateobject) · [English](EN-UO-Topic-items-Part-2#uo-updateobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-updateobject) · [Français](FR-UO-Topic-items-Part-2#uo-updateobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-updateobject) · [Español](ES-UO-Topic-items-Part-2#uo-updateobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-updateobject) · [日本語](JA-UO-Topic-items-Part-2#uo-updateobject) · [한국어](KO-UO-Topic-items-Part-2#uo-updateobject)

<a name="uo-updateobject-firme-c"></a>
### Firme C#

```csharp
void UO.UpdateObject(object? id);
```

Richiede un aggiornamento a un oggetto già caricato.

<a name="uo-updateobject-parametri"></a>
### Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-updateobject-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-updateobject-comportamento"></a>
### Comportamento

- Per Mobile, viene chiamato RequestMobileStatus(..., true), per Articolo - SingleClick. Se serial non è presente in entrambe le tabelle locali, non vi è alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-updateobject-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-updateobject-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="uo-updateobject-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede un aggiornamento a un oggetto già caricato.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Per Mobile, viene chiamato RequestMobileStatus(..., true), per Articolo - SingleClick. Se serial non è presente in entrambe le tabelle locali, non vi è alcuna azione. Questo non sta scaricando un oggetto sconosciuto o confermando un aggiornamento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updateobject-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updateobject-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
#### `UO.UpdateObject(id)` — `UO.UpdateObject(Any)`

**Parametri:** `id` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateObject`](IT-Runtime-Helpers-0#helper-0d345d055a27ec35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](IT-Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usefromground"></a>
## UO.UseFromGround

[Українська](UO-Topic-items-Part-2#uo-usefromground) · [Русский](RU-UO-Topic-items-Part-2#uo-usefromground) · [English](EN-UO-Topic-items-Part-2#uo-usefromground) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usefromground) · [Français](FR-UO-Topic-items-Part-2#uo-usefromground) · [Italiano](IT-UO-Topic-items-Part-2#uo-usefromground) · [Español](ES-UO-Topic-items-Part-2#uo-usefromground) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usefromground) · [日本語](JA-UO-Topic-items-Part-2#uo-usefromground) · [한국어](KO-UO-Topic-items-Part-2#uo-usefromground)

<a name="uo-usefromground-firme-c"></a>
### Firme C#

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

Cerca un oggetto del graphic dato sul terreno/nel mondo e richiama immediatamente la sua applicazione. Solitamente utilizzato per oggetti vicini, come l'apertura di uno zaino. Una caratteristica importante di questo runtime: la ricerca è basata su FindType e può trovare anche mobile con lo stesso body; Questa non è strettamente una selezione di soli articoli. Per gli elementi con un raggio esplicito e una selezione più vicina, utilizzare UseType(..., ground, ...).

<a name="uo-usefromground-parametri"></a>
### Parametri

- `type` - Obbligatorio graphic. Ad esempio, 0x0E75 è uno zaino. Numero o stringa esadecimale numerica; numero negativo/0xFFFF — qualsiasi graphic. Valori corporei come 0x0190 (maschio) e 0x0191 (femmina) possono selezionare mobile; non sostituirli con l'elemento type. Con questo modulo non vengono trasmessi due tipi contemporaneamente.
- `color` - Opzionale hue, predefinito - 1 (qualsiasi). Numero negativo/0xFFFF - qualsiasi, 0 - solo hue 0. Non ci sono altri parametri: contenitore, distanza, più vicino e maxZ non vengono aggiunti a questo comando.

<a name="uo-usefromground-valore-restituito"></a>
### Valore restituito

int - serial del primo oggetto trovato, passato a UseObject, o 0. Questo non è il numero di oggetti, non graphic e non true/false. L'oggetto potrebbe essere trovato, ma il server potrebbe non consentirne l'utilizzo. Controlla l'id != 0 e l'effetto di gioco previsto separatamente.

<a name="uo-usefromground-comportamento"></a>
### Comportamento

- Utilizza la corrente FindDistance e FindVertical, tiene conto di Ignore. Il contenitore di ricerca è fisso come ground, il contenuto nidificato non viene attraversato. I cellulari escludono self; non esiste alcuna restrizione separata su vita/visibilità/notorietà.
- Aggiorna FindItem/FindCount/GetFoundItems con tutte le corrispondenze della ricerca, ma applica solo il primo risultato. Non è garantito quello più vicino; gli oggetti del mondo vengono controllati prima dei cellulari.
- Non raccoglie un oggetto nello zaino, non muove il personaggio, non attende la risposta del server o la fine del bersaglio. Se non c'è corrispondenza, stampa un messaggio. Per effettuare la ricerca senza un'azione, utilizzare [UO.FindType](IT-UO-Topic-search-Part-2#uo-findtype).

<a name="uo-usefromground-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-usefromground-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="uo-usefromground-1-apri-uno-zaino-sdraiato-di-tipo-standard---sceneggiatura-diretta"></a>
#### 1. Apri uno zaino sdraiato di tipo standard - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- solo type; qualsiasi hue. Vengono utilizzati gli attuali FindDistance/FindVertical. bag - ID del primo risultato, non necessariamente quello più vicino. Il contenuto si aprirà solo se il server lo consente.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-2-applicare-uno-zaino-del-colore-desiderato-vicino-alla-stessa-altezza---funzione-script"></a>
#### 2. Applicare uno zaino del colore desiderato vicino alla stessa altezza - funzione script

**Parametri e flusso di esecuzione:**

- La ricerca è limitata a due celle e lo stesso Z. Il colore 0x0044 è dato a titolo di esempio: sostituiscilo con hue del tuo articolo. Le impostazioni vengono ripristinate anche in caso di errore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usefromground-3-funzione-completa-con-raggio-di-ricerca-esplicito---classe-di-script"></a>
#### 3. Funzione completa con raggio di ricerca esplicito - Classe di script

**Parametri e flusso di esecuzione:**

- raggio specifica FindDistance anziché il terzo argomento UseFromGround. 3000 ms — tempo di visualizzazione dell'esempio, non di conferma dell'apertura; tipo di finestra 3 - contenitore. I risultati di questa ricerca rimangono in Trova*.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-usefromground-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
#### `UO.UseFromGround(type)` — `UO.UseFromGround(Any)`

**Parametri:** `type` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](IT-Runtime-Helpers-7#helper-7c3322fdf58085fd).
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](IT-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a name="uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
#### `UO.UseFromGround(type, color)` — `UO.UseFromGround(Any,Any)`

**Parametri:** `type` (Any), `color` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](IT-Runtime-Helpers-E#helper-e10d286d9d9c23d5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useitemonmobile"></a>
## UO.UseItemOnMobile

[Українська](UO-Topic-items-Part-2#uo-useitemonmobile) · [Русский](RU-UO-Topic-items-Part-2#uo-useitemonmobile) · [English](EN-UO-Topic-items-Part-2#uo-useitemonmobile) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useitemonmobile) · [Français](FR-UO-Topic-items-Part-2#uo-useitemonmobile) · [Italiano](IT-UO-Topic-items-Part-2#uo-useitemonmobile) · [Español](ES-UO-Topic-items-Part-2#uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useitemonmobile) · [日本語](JA-UO-Topic-items-Part-2#uo-useitemonmobile) · [한국어](KO-UO-Topic-items-Part-2#uo-useitemonmobile)

<a name="uo-useitemonmobile-firme-c"></a>
### Firme C#

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

Prepara il bersaglio del personaggio e usa l'oggetto.

<a name="uo-useitemonmobile-parametri"></a>
### Parametri

- `itemSerial` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `targetSerial` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-useitemonmobile-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-useitemonmobile-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility chiama prima il bridge.WaitTargetObject(TargetSerial), poi il bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate bridge dirette non aggiornano il runtime TicksTarget/TicksUse.
- Non controlla il tipo di destinazione/elemento e non attende il cursore. Preparare il bersaglio prima dell'uso impedisce di perdere un bersaglio che arriva rapidamente, ma il server determina comunque se l'azione è valida.

<a name="uo-useitemonmobile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-useitemonmobile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="uo-useitemonmobile-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Prepara il bersaglio del personaggio e usa l'oggetto.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="uo-useitemonmobile-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility chiama prima il bridge.WaitTargetObject(TargetSerial), poi il bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate bridge dirette non aggiornano il runtime TicksTarget/TicksUse.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useitemonmobile-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non controlla il tipo di destinazione/elemento e non attende il cursore. Preparare il bersaglio prima dell'uso impedisce di perdere un bersaglio che arriva rapidamente, ma il server determina comunque se l'azione è valida.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useitemonmobile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
#### `UO.UseItemOnMobile(itemSerial, targetSerial)` — `UO.UseItemOnMobile(Any,Any)`

**Parametri:** `itemSerial` (Any), `targetSerial` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-cf55c9559afdaa21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](IT-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useobject"></a>
## UO.UseObject

[Українська](UO-Topic-items-Part-2#uo-useobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useobject) · [English](EN-UO-Topic-items-Part-2#uo-useobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useobject) · [Français](FR-UO-Topic-items-Part-2#uo-useobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useobject) · [Español](ES-UO-Topic-items-Part-2#uo-useobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useobject)

<a name="uo-useobject-firme-c"></a>
### Firme C#

```csharp
void UO.UseObject(object? objID);
```

Richiede l'utilizzo di un oggetto da serial. Chiamate del bridge GameActions.DoubleClick; L'elemento non è stato cercato type.

<a name="uo-useobject-parametri"></a>
### Parametri

- `objID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-useobject-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-useobject-comportamento"></a>
### Comportamento

- GetObject consente l'alias; il nome sconosciuto dà -1. Dopo la chiamata, il runtime aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-useobject-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-useobject-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="uo-useobject-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede l'utilizzo di un oggetto da serial. Chiamate del bridge GameActions.DoubleClick; L'elemento non è stato cercato type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useobject-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- GetObject consente l'alias; il nome sconosciuto dà -1. Dopo la chiamata, il runtime aggiorna TicksUse con il valore di UO.Timer; Questo è il momento della richiesta, non della conferma da parte del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useobject-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useobject-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-useobject-uouseobjectobjid--uouseobjectany"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Any)`

**Parametri:** `objID` (Any/Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6bae7e7fb796a47e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a name="uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Integer)`

**Parametri:** `objID` (Any/Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-9#helper-90cb4c05306cf655).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a name="uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(String)`

**Parametri:** `objID` (Any/Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-6#helper-61f77dc98822ac2d).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usetype"></a>
## UO.UseType

[Українська](UO-Topic-items-Part-2#uo-usetype) · [Русский](RU-UO-Topic-items-Part-2#uo-usetype) · [English](EN-UO-Topic-items-Part-2#uo-usetype) · [Deutsch](DE-UO-Topic-items-Part-2#uo-usetype) · [Français](FR-UO-Topic-items-Part-2#uo-usetype) · [Italiano](IT-UO-Topic-items-Part-2#uo-usetype) · [Español](ES-UO-Topic-items-Part-2#uo-usetype) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-usetype) · [日本語](JA-UO-Topic-items-Part-2#uo-usetype) · [한국어](KO-UO-Topic-items-Part-2#uo-usetype)

<a name="uo-usetype-firme-c"></a>
### Firme C#

```csharp
int UO.UseType(object? @type);
int UO.UseType(object? @type, object? color);
int UO.UseType(object? @type, object? color, object? container);
int UO.UseType(object? @type, object? color, object? container, object? distance);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest, object? maxZ);
```

Trova un elemento del graphic/type desiderato e lo applica. Ad esempio, bevi una pozione da uno zaino, apri uno zaino vicino o usa un oggetto da un contenitore selezionato. Questo comando non cerca né sposta il personaggio. Se un elemento richiede un ambito, l'obiettivo deve essere preparato separatamente.

<a name="uo-usetype-parametri"></a>
### Parametri

- `type` — Grafica dell'articolo: numero o stringa esadecimale; ad esempio, 0x0F0C è un tipo di pozione curativa, 0x0E75 è uno zaino. Questo non è un carattere serial o body. Un numero negativo o 0xFFFF consente qualsiasi type; per un'azione significativa, è meglio graphic accurato.
- `color` — Tonalità dell'elemento, predefinita - 1 (qualsiasi). Qualsiasi numero negativo o 0xFFFF rimuove il filtro; 0 sceglie l'oggetto non verniciato. Non la notorietà e non il colore del testo.
- `container` — Predefinito -1: il tuo zaino e i sottocontainer caricati. "my" significa la stessa cosa. "backpack" o l'esplicito serial del contenitore specifica la radice dell'attraversamento ricorsivo. ground/"ground"/UO.Ground(), i numerici 0/1 denotano solo oggetti del mondo. Self non è sinonimo di backpack; utilizzare uno zaino esplicito. Un alias di oggetto sconosciuto/nullo può essere risolto come uno zaino: prima controlla il contenitore trasferito usando Exists.
- `distance` — Intervallo geometrico massimo X/Y, non la lunghezza del percorso. L'argomento predefinito o negativo è FindDistance. 0 significa la stessa cella. Per gli oggetti in un contenitore, il cliente tiene conto della distanza dal proprietario.
- `nearest` — Predefinito true: seleziona la cosa più vicina, se uguale, quella più piccola serial. false: trovato per primo nell'attraversamento senza ordinamento. Non il numero di articoli o la modalità di esecuzione.
- `maxZ` — Massima differenza assoluta tra l'altezza del mondo Z e il personaggio. L'argomento predefinito o negativo è FindVertical. 0 richiede la stessa Z. Per l'oggetto nella borsa viene utilizzata l'altezza del contenitore esterno a terra o il carattere del proprietario; le coordinate Gump interne non sono considerate coordinate mondiali. Questo è un filtro di altezza, non un controllo della pedonabilità o della linea di vista.

<a name="uo-usetype-valore-restituito"></a>
### Valore restituito

int - serial dell'articolo per il quale viene chiamato UseObject; 0 se non ci sono corrispondenze. Anche la registrazione con ReturnKind object? in realtà restituisce un numero. Questo non è true/false o conferma d'uso da parte del server: controlla used != 0 anziché used == true. Affinché l'effetto abbia esito positivo, è necessario un controllo separato dello stato, del contenuto o del registro.

<a name="uo-usetype-comportamento"></a>
### Comportamento

- Da 1 a 6 argomenti. Per impostare l'intervallo, specificare anche colore e contenitore. Per specificare maxZ, completare tutte e sei le posizioni. Array type, maschera tramite | e obiettivi aggiuntivi non sono accettati da questo comando.
- Le forme regolari con int/string e le forme estese utilizzano CompactUseType: solo elementi, Ignore, distanza e altezza; i contenitori vengono attraversati in modo ricorsivo sul contenuto già caricato. Il contenitore di caricamento non si apre automaticamente. FindItem/FindCount/GetFoundItems non vengono aggiornati da questo ramo.
- L'altezza dei proprietari e dei contenitori condivisi viene calcolata una volta per chiamata per evitare di ripetere l'attraversamento per ogni stack. Una catena di contenitori circolare o eccessivamente profonda (collegamenti 128 senza radice trovata) non viene utilizzata come corrispondenza di altezza.
- Mantiene una registrazione compatibile comune di due object?: instrada una chiamata al bridge.UseType utilizzando FindType sullo zaino, aggiornando Trova* e selezionando il primo risultato. Per una forma compatta prevedibile, utilizzare int/string anziché conversioni implicite di tipi di valore inappropriati.
- UseObject invia un'azione di lancio, ma il comando non attende il bersaglio, la guarigione, il bere, l'apertura di una finestra o il guasto del server. L'intervallo di ricerca non estende l'intervallo di utilizzo consentito dal server.
- Se non c'è corrispondenza, il modulo compatto stampa il messaggio e restituisce 0. Se non è presente alcun carattere/collegamento, il risultato non deve essere considerato permesso di agire. Per ID preciso utilizzare [UO.UseObject](IT-UO-Topic-items-Part-2#uo-useobject).

<a name="uo-usetype-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-usetype-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="uo-usetype-1-applica-una-pozione-curativa-da-uno-zaino---sceneggiatura-diretta"></a>
#### 1. Applica una pozione curativa da uno zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0F0C è un esempio di un tipo standard di pozione curativa. Il server può rifiutare l'azione a causa delle condizioni del carattere, della latenza o delle proprie regole. Colore e gamma non sono specificati separatamente: si applicano le impostazioni predefinite.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usetype-2-apri-lo-zaino-più-vicino-a-terra-entro-due-celle---funzione-script"></a>
#### 2. Apri lo zaino più vicino a terra entro due celle - funzione script

**Parametri e flusso di esecuzione:**

- 0x0E75 — type di uno zaino, -1 — qualsiasi hue, ground — oggetti del mondo. 2 - celle X/Y, true - più vicine, 4 - differenza Z. Restituzione bagaglio — ID. L'accesso ai contenuti è determinato dal server; la squadra non ritira lo zaino.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-usetype-3-utilizza-un-oggetto-da-un-contenitore-preselezionato---classe-di-scenario"></a>
#### 3. Utilizza un oggetto da un contenitore preselezionato - classe di scenario

**Parametri e flusso di esecuzione:**

- itemType — graphic cose, fonte — contenitore serial separato. L'aiutante restituisce serial/0 come UseType. Anche un oggetto trovato può essere impedito dal server di essere utilizzato da qualcun altro o da un contenitore remoto.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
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
<a name="uo-usetype-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-usetype-uousetypetype--uousetypeinteger"></a>
#### `UO.UseType(type)` — `UO.UseType(Integer)`

**Parametri:** `type` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-D#helper-d554c24c718b2f64).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a name="uo-usetype-uousetypetype--uousetypestring"></a>
#### `UO.UseType(type)` — `UO.UseType(String)`

**Parametri:** `type` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-C#helper-cad298ba9bb0c0ae).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a name="uo-usetype-uousetypetype-color--uousetypeanyany"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Any,Any)`

**Parametri:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Risultato:** `int` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-8#helper-810b98a09b752bc9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](IT-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a name="uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,Integer)`

**Parametri:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-6#helper-6a4068436c7d1372).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a name="uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,String)`

**Parametri:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-F#helper-f2568455b9f36ecf).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a name="uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,Integer)`

**Parametri:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-4#helper-4664712bde2ea54b).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a name="uo-usetype-uousetypetype-color--uousetypestringstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,String)`

**Parametri:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-8#helper-8a0726e6499cc3df).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](IT-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a name="uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**Parametri:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E.md#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useworldobject"></a>
## UO.UseWorldObject

[Українська](UO-Topic-items-Part-2#uo-useworldobject) · [Русский](RU-UO-Topic-items-Part-2#uo-useworldobject) · [English](EN-UO-Topic-items-Part-2#uo-useworldobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-useworldobject) · [Français](FR-UO-Topic-items-Part-2#uo-useworldobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-useworldobject) · [Español](ES-UO-Topic-items-Part-2#uo-useworldobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-useworldobject) · [日本語](JA-UO-Topic-items-Part-2#uo-useworldobject) · [한국어](KO-UO-Topic-items-Part-2#uo-useworldobject)

<a name="uo-useworldobject-firme-c"></a>
### Firme C#

```csharp
void UO.UseWorldObject(object? serialOrName);
```

Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

<a name="uo-useworldobject-parametri"></a>
### Parametri

- `serialOrName` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-useworldobject-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-useworldobject-comportamento"></a>
### Comportamento

- Registrato nei metadati direttamente su UserObject. Questo è un uso normale di serial, non una ricerca a livello di server.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-useworldobject-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-useworldobject-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="uo-useworldobject-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseWorldObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useworldobject-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Registrato nei metadati direttamente su UserObject. Questo è un uso normale di serial, non una ricerca a livello di server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseWorldObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useworldobject-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseWorldObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useworldobject-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
#### `UO.UseWorldObject(serialOrName)` — `UO.UseWorldObject(Any)`

**Parametri:** `serialOrName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](IT-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userobject"></a>
## UO.UserObject

[Українська](UO-Topic-items-Part-2#uo-userobject) · [Русский](RU-UO-Topic-items-Part-2#uo-userobject) · [English](EN-UO-Topic-items-Part-2#uo-userobject) · [Deutsch](DE-UO-Topic-items-Part-2#uo-userobject) · [Français](FR-UO-Topic-items-Part-2#uo-userobject) · [Italiano](IT-UO-Topic-items-Part-2#uo-userobject) · [Español](ES-UO-Topic-items-Part-2#uo-userobject) · [繁體中文](ZH-TW-UO-Topic-items-Part-2#uo-userobject) · [日本語](JA-UO-Topic-items-Part-2#uo-userobject) · [한국어](KO-UO-Topic-items-Part-2#uo-userobject)

<a name="uo-userobject-firme-c"></a>
### Firme C#

```csharp
void UO.UserObject(object? serialOrName);
```

Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

<a name="uo-userobject-parametri"></a>
### Parametri

- `serialOrName` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-userobject-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-userobject-comportamento"></a>
### Comportamento

- Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato né aggiunge il nome AddObject.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-userobject-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-userobject-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="uo-userobject-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Abilita da serialOrName a GetObject e chiama UseObject. Il nome della stringa è un alias dell'oggetto, non il nome graphic/type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UserObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userobject-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Stesso percorso di utilizzo di UO.UseWorldObject. Il comando non crea un oggetto personalizzato né aggiunge il nome AddObject.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UserObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-userobject-3-funzione-di-supporto-completa-classe-di-script"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UserObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userobject-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
#### `UO.UserObject(serialOrName)` — `UO.UserObject(Any)`

**Parametri:** `serialOrName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](IT-Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
