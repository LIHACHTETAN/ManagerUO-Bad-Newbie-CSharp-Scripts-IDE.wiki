[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Personaggi e creature

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Personaggi, NPC, mostri e animali domestici già conosciuti dal cliente. Serial definisce una creatura specifica, body/type la sua grafica; questi sono significati diversi.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Players | [UO.GetMobiles](IT-UO-Topic-mobiles#uo-getmobiles) · [UO.FindMobile](IT-UO-Topic-search-Part-2#uo-findmobile) |
| NPC | [UO.IsNpc](IT-UO-Topic-mobiles#uo-isnpc) · [UO.FindMobile](IT-UO-Topic-search-Part-2#uo-findmobile) |
| Monsters | [UO.FindType](IT-UO-Topic-search-Part-2#uo-findtype) · [UO.FindMobile](IT-UO-Topic-search-Part-2#uo-findmobile) |
| Pets | [UO.GetPetsCurrent](IT-UO-Topic-mobiles#uo-getpetscurrent) · [UO.GetPetsMax](IT-UO-Topic-mobiles#uo-getpetsmax) |
| Followers | [UO.GetFollowers](IT-UO-Topic-mobiles#uo-getfollowers) · [UO.GetFollowersMax](IT-UO-Topic-mobiles#uo-getfollowersmax) |
| Name / Serial / Body | [UO.GetName](IT-UO-Topic-items#uo-getname) · [UO.GetSerial](IT-UO-Topic-items#uo-getserial) · [UO.GetType](IT-UO-Topic-items#uo-gettype) |
| Coordinate | [UO.GetX](IT-UO-Topic-world-geometry#uo-getx) · [UO.GetY](IT-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](IT-UO-Topic-world-geometry-Part-2#uo-getz) |
| Distance | [UO.GetDistance](IT-UO-Topic-world-geometry#uo-getdistance) |
| Notoriety | [UO.Notoriety](IT-UO-Topic-mobiles#uo-notoriety) |
| Status | [UO.GetStatus](IT-UO-Topic-character-Part-3#uo-getstatus) · [UO.Alive](IT-UO-Topic-character#uo-alive) · [UO.Dead](IT-UO-Topic-character#uo-dead) · [UO.Hidden](IT-UO-Topic-character-Part-3#uo-hidden) · [UO.Poisoned](IT-UO-Topic-character-Part-4#uo-poisoned) · [UO.Paralyzed](IT-UO-Topic-character-Part-4#uo-paralyzed) |
| Rename | [UO.Rename](IT-UO-Topic-mobiles#uo-rename) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Giocatori / NPC / Mostri

[UO.GetMobile](IT-UO-Topic-mobiles#uo-getmobile) · [UO.GetMobiles](IT-UO-Topic-mobiles#uo-getmobiles) · [UO.IsNpc](IT-UO-Topic-mobiles#uo-isnpc)

### Animali domestici / Followers

[UO.Followers](IT-UO-Topic-mobiles#uo-followers) · [UO.GetFollowers](IT-UO-Topic-mobiles#uo-getfollowers) · [UO.FollowersMax](IT-UO-Topic-mobiles#uo-followersmax) · [UO.GetFollowersMax](IT-UO-Topic-mobiles#uo-getfollowersmax) · [UO.PetsCurrent](IT-UO-Topic-mobiles#uo-petscurrent) · [UO.GetPetsCurrent](IT-UO-Topic-mobiles#uo-getpetscurrent) · [UO.PetsMax](IT-UO-Topic-mobiles#uo-petsmax) · [UO.GetPetsMax](IT-UO-Topic-mobiles#uo-getpetsmax)

### Notoriety

[UO.Notoriety](IT-UO-Topic-mobiles#uo-notoriety) · [UO.GetNotoriety](IT-UO-Topic-mobiles#uo-getnotoriety)

### Rename

[UO.CanChangeName](IT-UO-Topic-mobiles#uo-canchangename) · [UO.MobileCanBeRenamed](IT-UO-Topic-mobiles#uo-mobilecanberenamed) · [UO.Rename](IT-UO-Topic-mobiles#uo-rename) · [UO.RenameMobile](IT-UO-Topic-mobiles#uo-renamemobile)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetMobiles

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-mobiles#uo-getmobiles)

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetNotoriety

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-mobiles#uo-getnotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

## Riferimento completo dei comandi

---

<a name="uo-canchangename"></a>
## UO.CanChangeName

[Українська](UO-Topic-mobiles#uo-canchangename) · [Русский](RU-UO-Topic-mobiles#uo-canchangename) · [English](EN-UO-Topic-mobiles#uo-canchangename) · [Deutsch](DE-UO-Topic-mobiles#uo-canchangename) · [Français](FR-UO-Topic-mobiles#uo-canchangename) · [Italiano](IT-UO-Topic-mobiles#uo-canchangename) · [Español](ES-UO-Topic-mobiles#uo-canchangename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-canchangename) · [日本語](JA-UO-Topic-mobiles#uo-canchangename) · [한국어](KO-UO-Topic-mobiles#uo-canchangename)

<a name="uo-canchangename-firme-c"></a>
### Firme C#

```csharp
int UO.CanChangeName(object? id);
```

Controlla il segno noto del client della capacità di rinominare mobile.

<a name="uo-canchangename-parametri"></a>
### Parametri

- `id` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.

<a name="uo-canchangename-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo IsRenamable. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-canchangename-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

<a name="uo-canchangename-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-canchangename-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="uo-canchangename-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canchangename-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo IsRenamable. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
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

<a name="uo-canchangename-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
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
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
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
<a name="uo-canchangename-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**Parametri:** `id` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](IT-Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](IT-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-followers"></a>
## UO.Followers

[Українська](UO-Topic-mobiles#uo-followers) · [Русский](RU-UO-Topic-mobiles#uo-followers) · [English](EN-UO-Topic-mobiles#uo-followers) · [Deutsch](DE-UO-Topic-mobiles#uo-followers) · [Français](FR-UO-Topic-mobiles#uo-followers) · [Italiano](IT-UO-Topic-mobiles#uo-followers) · [Español](ES-UO-Topic-mobiles#uo-followers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followers) · [日本語](JA-UO-Topic-mobiles#uo-followers) · [한국어](KO-UO-Topic-mobiles#uo-followers)

<a name="uo-followers-firme-c"></a>
### Firme C#

```csharp
int UO.Followers();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot di controllo degli animali domestici occupati.

<a name="uo-followers-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-followers-valore-restituito"></a>
### Valore restituito

int - slot di controllo animali occupati, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-followers-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Followers se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsCurrent/Followers segnala gli slot di controllo occupati dal suo stato type >= 3. Un animale domestico può occupare più slot; Le regole per le creature evocate e addomesticate sono stabilite dal server. Questo non è il numero di mobile visibili, non l'elenco degli animali domestici ID e non il numero di animali nelle vicinanze.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-followers-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-followers-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Followers();
UO.Print("Followers: " + Convert.ToString(result));
```

<a name="uo-followers-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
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

<a name="uo-followers-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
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

<a name="uo-followers-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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

        var current = UO.Followers();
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
<a name="uo-followers-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-followers-uofollowers--uofollowers"></a>
#### `UO.Followers()` — `UO.Followers()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`](Runtime-Helpers-F.md#helper-f2cd726d2294c454).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-followersmax"></a>
## UO.FollowersMax

[Українська](UO-Topic-mobiles#uo-followersmax) · [Русский](RU-UO-Topic-mobiles#uo-followersmax) · [English](EN-UO-Topic-mobiles#uo-followersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-followersmax) · [Français](FR-UO-Topic-mobiles#uo-followersmax) · [Italiano](IT-UO-Topic-mobiles#uo-followersmax) · [Español](ES-UO-Topic-mobiles#uo-followersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followersmax) · [日本語](JA-UO-Topic-mobiles#uo-followersmax) · [한국어](KO-UO-Topic-mobiles#uo-followersmax)

<a name="uo-followersmax-firme-c"></a>
### Firme C#

```csharp
int UO.FollowersMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

<a name="uo-followersmax-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-followersmax-valore-restituito"></a>
### Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-followersmax-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-followersmax-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-followersmax-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="uo-followersmax-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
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

<a name="uo-followersmax-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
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

<a name="uo-followersmax-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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
        var maximum = UO.FollowersMax();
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
<a name="uo-followersmax-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-followersmax-uofollowersmax--uofollowersmax"></a>
#### `UO.FollowersMax()` — `UO.FollowersMax()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`](Runtime-Helpers-0.md#helper-0105e30390d979e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfollowers"></a>
## UO.GetFollowers

[Українська](UO-Topic-mobiles#uo-getfollowers) · [Русский](RU-UO-Topic-mobiles#uo-getfollowers) · [English](EN-UO-Topic-mobiles#uo-getfollowers) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowers) · [Français](FR-UO-Topic-mobiles#uo-getfollowers) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowers) · [Español](ES-UO-Topic-mobiles#uo-getfollowers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowers) · [日本語](JA-UO-Topic-mobiles#uo-getfollowers) · [한국어](KO-UO-Topic-mobiles#uo-getfollowers)

<a name="uo-getfollowers-firme-c"></a>
### Firme C#

```csharp
int UO.GetFollowers();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot di controllo degli animali domestici occupati.

<a name="uo-getfollowers-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getfollowers-valore-restituito"></a>
### Valore restituito

int - slot di controllo animali occupati, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-getfollowers-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Followers se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsCurrent/Followers segnala gli slot di controllo occupati dal suo stato type >= 3. Un animale domestico può occupare più slot; Le regole per le creature evocate e addomesticate sono stabilite dal server. Questo non è il numero di mobile visibili, non l'elenco degli animali domestici ID e non il numero di animali nelle vicinanze.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-getfollowers-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getfollowers-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFollowers();
UO.Print("GetFollowers: " + Convert.ToString(result));
```

<a name="uo-getfollowers-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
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

<a name="uo-getfollowers-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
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

<a name="uo-getfollowers-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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
<a name="uo-getfollowers-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getfollowers-uogetfollowers--uogetfollowers"></a>
#### `UO.GetFollowers()` — `UO.GetFollowers()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`](Runtime-Helpers-8.md#helper-80b49df5e3c4b298).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfollowersmax"></a>
## UO.GetFollowersMax

[Українська](UO-Topic-mobiles#uo-getfollowersmax) · [Русский](RU-UO-Topic-mobiles#uo-getfollowersmax) · [English](EN-UO-Topic-mobiles#uo-getfollowersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowersmax) · [Français](FR-UO-Topic-mobiles#uo-getfollowersmax) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowersmax) · [Español](ES-UO-Topic-mobiles#uo-getfollowersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowersmax) · [日本語](JA-UO-Topic-mobiles#uo-getfollowersmax) · [한국어](KO-UO-Topic-mobiles#uo-getfollowersmax)

<a name="uo-getfollowersmax-firme-c"></a>
### Firme C#

```csharp
int UO.GetFollowersMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

<a name="uo-getfollowersmax-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getfollowersmax-valore-restituito"></a>
### Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-getfollowersmax-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-getfollowersmax-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getfollowersmax-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetFollowersMax();
UO.Print("GetFollowersMax: " + Convert.ToString(result));
```

<a name="uo-getfollowersmax-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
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

<a name="uo-getfollowersmax-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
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

<a name="uo-getfollowersmax-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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
<a name="uo-getfollowersmax-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getfollowersmax-uogetfollowersmax--uogetfollowersmax"></a>
#### `UO.GetFollowersMax()` — `UO.GetFollowersMax()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`](Runtime-Helpers-6.md#helper-65f249dc3519389d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmobile"></a>
## UO.GetMobile

[Українська](UO-Topic-mobiles#uo-getmobile) · [Русский](RU-UO-Topic-mobiles#uo-getmobile) · [English](EN-UO-Topic-mobiles#uo-getmobile) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobile) · [Français](FR-UO-Topic-mobiles#uo-getmobile) · [Italiano](IT-UO-Topic-mobiles#uo-getmobile) · [Español](ES-UO-Topic-mobiles#uo-getmobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobile) · [日本語](JA-UO-Topic-mobiles#uo-getmobile) · [한국어](KO-UO-Topic-mobiles#uo-getmobile)

<a name="uo-getmobile-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetMobile(object? id);
```

Raccoglie un record compatto di proprietà una per una ID.

<a name="uo-getmobile-parametri"></a>
### Parametri

- `id` — Seriale/ID di un oggetto specifico: int, stringa decimale/esadecimale o set alias self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

<a name="uo-getmobile-valore-restituito"></a>
### Valore restituito

Matrice di campi 9: [0] int serial, [1] string nome, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notorietà, [8] int direzione 0..7. Per lo sconosciuto ID l'array ha anche campi 9: il ID passato è memorizzato, il nome è vuoto, le proprietà numeriche non disponibili sono 0. Questo non è un record Pascal completo di TMobile.

<a name="uo-getmobile-comportamento"></a>
### Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Avere nove campi non conferma l'esistenza del personaggio; utilizzare Exists. Il comando stesso non verifica che ID appartenga a Mobile. Potrebbero essere restituiti il ​​nome/le coordinate dell'elemento e le proprietà di zero caratteri.
- HP/MaxHP di un altro personaggio dipende dalla scala inviata dal server. Z è l'altezza, non il livello dell'attrezzatura.

<a name="uo-getmobile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getmobile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetMobile("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobile-1-leggi-il-nome-e-la-salute-del-tuo-personaggio-sceneggiatura-diretta"></a>
#### 1. Leggi il nome e la salute del tuo personaggio: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- ID=self. [1] è il nome, [5]/[6] sono l'attuale e massimo HP, non Mana.
- L'array ha nove campi fissi. Nome vuoto e 0/0 sono possibili prima di entrare nel mondo.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

<a name="uo-getmobile-2-leggere-le-coordinate-del-carattere-selezionato---funzione-script"></a>
#### 2. Leggere le coordinate del carattere selezionato - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget dovrebbe puntare al personaggio. [2]/[3]/[4] - X/Y/Z del mondo.
- Innanzitutto viene verificata la presenza dell'oggetto. Se il bersaglio è un oggetto nella borsa, le coordinate si riferiscono al suo gump.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobile-3-controlla-lo-stato-della-classe-di-script-mobile-selezionata"></a>
#### 3. Controlla lo stato della classe di script Mobile selezionata

**Parametri e flusso di esecuzione:**

- [7] - significa notorietà, [8] - direzione 0..7. Nessun campo è type.
- Il comando legge i dati conosciuti, non dirige il personaggio né cambia la modalità di combattimento.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmobile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getmobile-uogetmobileid--uogetmobileany"></a>
#### `UO.GetMobile(id)` — `UO.GetMobile(Any)`

**Parametri:** `id` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-af1b3c5f8d25a804).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](IT-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](IT-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getmobile":

                {

                    int id = Arg(0);

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),

                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),

                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmobiles"></a>
## UO.GetMobiles

[Українська](UO-Topic-mobiles#uo-getmobiles) · [Русский](RU-UO-Topic-mobiles#uo-getmobiles) · [English](EN-UO-Topic-mobiles#uo-getmobiles) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobiles) · [Français](FR-UO-Topic-mobiles#uo-getmobiles) · [Italiano](IT-UO-Topic-mobiles#uo-getmobiles) · [Español](ES-UO-Topic-mobiles#uo-getmobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobiles) · [日本語](JA-UO-Topic-mobiles#uo-getmobiles) · [한국어](KO-UO-Topic-mobiles#uo-getmobiles)

<a name="uo-getmobiles-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? distance);
dynamic UO.GetMobiles(object? distance, object? notoriety);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly, object? visibleOnly);
```

Ottiene un array ID di caratteri caricati corrispondenti/NPC. È necessario quando lo script deve controllare diversi target, selezionarne uno proprio, calcolare l'ambiente o aggiungere la propria condizione prima di un'azione.

<a name="uo-getmobiles-parametri"></a>
### Parametri

- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerabile. Il numero indica uno stato; "5|6" o un array di numeri - uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "qualsiasi", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona il nemico invece di selezionare automaticamente qualsiasi NPC/mostro; i valori effettivi dipendono dal server.
- `body` - Grafica del corpo del personaggio/NPC, non ID di un personaggio specifico e non type dell'armatura indossata. Un numero, una stringa esadecimale, la stringa "0x0190|0x0191" o un array di numeri. 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. La maschera unisce entrambi i corpi. L'elenco non include automaticamente altre razze, fantasmi o trasformazioni; tabella dei tipi di corpo grafico standard. Un numero negativo (-1 per impostazione predefinita), 0xFFFF, "qualsiasi", una stringa vuota o un solo array vuoto - qualsiasi corpo. Il testo sconosciuto senza un numero valido produce un risultato vuoto.
- `maxZ` — Massimi addominali (Z del bersaglio - Z del proprio personaggio), inclusi, in unità Z del mondo. Questo non è il numero di piani o di celle X/Y. maxZ=4 con il giocatore Z 10 consente il bersaglio Z 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene preso UO.FindVertical(). Sulle scale, una Z uguale può eliminare il bersaglio desiderato. Anche una piccola differenza in Z non dimostra l'accessibilità del pavimento.
- `nearest` - true/1 ordina l'array da vicino a lontano, quindi per serial se uguale. false/0 preserva l'ordine del cliente per impostazione predefinita. Questo non è un raggio aggiuntivo o la selezione di un oggetto.
- `includeSelf` - true/1 consente di abilitare self se tutti gli altri filtri e Ignore lo consentono. false/0 esclude self per impostazione predefinita. L'inclusione non garantisce la presenza di self nel risultato.
- `aliveOnly` - true/1 esclude i cellulari con IsDead != 0; false/0 non aggiunge questa condizione per impostazione predefinita. Non confrontare HP con zero, non cercare oggetti cadaveri e non garantire che l'obiettivo rimanga in vita dopo essere stato evocato.
- `visibleOnly` - true/1 richiede IsVisible=1 secondo lo stato attuale di ClassicUO; false/0 non aggiunge una condizione per impostazione predefinita. Questa è la visibilità dell'oggetto caricato per il client, non un controllo della linea di vista/muro. Per il controllo geometrico è presente un UO.CheckLOS separato con coordinate; il server potrebbe ancora rifiutare l'azione.

<a name="uo-getmobiles-valore-restituito"></a>
### Valore restituito

Array<int> - serial cellulari. Un array vuoto significa che non ci sono corrispondenze; controlla ArrayLength prima degli obiettivi[0]. Non body/type, non totale HP, non 1/0. La forma senza argomenti si applica ancora FindDistance/FindVertical/Ignore ed esclude self.

<a name="uo-getmobiles-comportamento"></a>
### Comportamento

- Ricerca locale: solo cellulari già scaricati. Ignore viene preso in considerazione; self è escluso, ad eccezione dell'esplicito includeSelf=true nei comandi che lo supportano. I contenitori e gli oggetti non sono mobili.
- Le condizioni si applicano insieme (AND). Le alternative valide all'interno di body/notorietà sono combinate tramite OR. La ricerca non cambia FindItem, FindCount e GetFoundItems.
- In body/notorietà, la maschera con numeri validi utilizza questi: "any|5" la limita ancora a 5. Gli elementi vuoti/non validi accanto ai numeri validi vengono ignorati. Per nessuna restrizione, passa -1 separatamente. Non portare questa regola a classMask: il nome della classe sconosciuta rifiuta l'intero elenco.
- Le squadre non aprono un'area del mondo, non corrono verso la meta e non controllano la percorribilità del percorso. Tra la selezione e l'elaborazione del server, lo stato del mondo può cambiare.
- La trasmissione di true e 1 è equivalente anche per i flag, false e 0. Anche altri numeri diversi da zero si convertono in true, ma 8/9 non sono modalità separate; usa chiaro true/false.
- Sono supportati gli argomenti posizionali 0..8. classMask e colore non sono presenti in questo comando; non riportare qui l'ordine degli argomenti AttackNearest.
- Array - istantanea ID. Il bersaglio potrebbe scomparire in seguito; ricontrolla Exists se c'è stata un'attesa tra la ricerca e l'azione. Niente attacca da solo.

<a name="uo-getmobiles-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getmobiles-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetMobiles(5, 2, -1, 8, true, false, true, true);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobiles-1-seleziona-lalleato-più-vicino-e-abilita-il-seguente-script-diretto"></a>
#### 1. Seleziona l'alleato più vicino e abilita il seguente script diretto

**Parametri e flusso di esecuzione:**

- nearestFirst=true rende gli alleati[0] gli alleati più vicini. Follow include la camminata in sottofondo; si ferma UO.Follow(0). Il nome/classe dell'alleato non è determinato da questo comando.

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-2-conta-i-bersagli-pericolosi-e-seleziona-unazione-in-base-al-loro-numero---funzione-script"></a>
#### 2. Conta i bersagli pericolosi e seleziona un'azione in base al loro numero - funzione script

**Parametri e flusso di esecuzione:**

- Qui neighbor=false è appropriato: il contatore è importante. ArrayLength è il numero di cellulari, non il numero di elementi nella pila. Alarm stampa un avviso nel registro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true);
    var count = ArrayLength(enemies);
    if (Truth(count == 1))
    {
        UO.Attack(enemies[0]);
    }
    else if (Truth(count > 1))
    {
        UO.Alarm();
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-3-elenco-sulla-stessa-cella-e-altezza-incluso-se-stesso-classe-di-script"></a>
#### 3. Elenco sulla stessa cella e altezza incluso se stesso: classe di script

**Parametri e flusso di esecuzione:**

- distanza=0 - identico X/Y, maxZ=0 - identico Z. body is limited to two graphic. includeSelf=true consente self, ma deve comunque corrispondere a body e aliveOnly. L'esempio riporta altri personaggi sulla stessa casella.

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
        var sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false);
        var i = 0;
        var others = 0;
        while (Truth(i < ArrayLength(sameCell)))
        {
            if (Truth(sameCell[i] != UO.GetSerial("self")))
            {
                others += 1;
            }

            i += 1;
        }

        if (Truth(others > 0))
        {
            UO.Alarm();
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmobiles-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getmobiles-uogetmobiles--uogetmobiles"></a>
#### `UO.GetMobiles()` — `UO.GetMobiles()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance--uogetmobilesany"></a>
#### `UO.GetMobiles(distance)` — `UO.GetMobiles(Any)`

**Parametri:** `distance` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety--uogetmobilesanyany"></a>
#### `UO.GetMobiles(distance, notoriety)` — `UO.GetMobiles(Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body--uogetmobilesanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body)` — `UO.GetMobiles(Any,Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any), `body` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz--uogetmobilesanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ)` — `UO.GetMobiles(Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest--uogetmobilesanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest)` — `UO.GetMobiles(Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself--uogetmobilesanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly--uogetmobilesanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly-visibleonly--uogetmobilesanyanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly, visibleOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](Runtime-Helpers-2.md#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](IT-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getnotoriety"></a>
## UO.GetNotoriety

[Українська](UO-Topic-mobiles#uo-getnotoriety) · [Русский](RU-UO-Topic-mobiles#uo-getnotoriety) · [English](EN-UO-Topic-mobiles#uo-getnotoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-getnotoriety) · [Français](FR-UO-Topic-mobiles#uo-getnotoriety) · [Italiano](IT-UO-Topic-mobiles#uo-getnotoriety) · [Español](ES-UO-Topic-mobiles#uo-getnotoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getnotoriety) · [日本語](JA-UO-Topic-mobiles#uo-getnotoriety) · [한국어](KO-UO-Topic-mobiles#uo-getnotoriety)

<a name="uo-getnotoriety-firme-c"></a>
### Firme C#

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? id);
```

Legge la reputazione del personaggio dal modello cliente.

<a name="uo-getnotoriety-parametri"></a>
### Parametri

- `id` — Oggetto opzionale solo nelle forme a parametro singolo specificate: serial numero/stringa esadecimale, "self", "lasttarget" o nome AddObject. Questo non è graphic/type. Senza discussione si legge il proprio carattere. Prima di leggere un altro oggetto, controlla UO.Exists; un nome sconosciuto non apre l'ambito.

<a name="uo-getnotoriety-valore-restituito"></a>
### Valore restituito

int — 0=sconosciuto, 1=innocente, 2=alleato, 3=grigio, 4=criminale, 5=nemico, 6=assassino, 7=invulnerabile. Questo è un codice di stato, non hue, karma o fama. Sconosciuto mobile dà 0.

<a name="uo-getnotoriety-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getnotoriety-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getnotoriety-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(result));
```

<a name="uo-getnotoriety-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La reputazione del personaggio è conservata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

<a name="uo-getnotoriety-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La reputazione del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnotoriety-3-leggi-la-proprietà-delloggetto-selezionato---classe-script"></a>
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
            var targetValue = UO.GetNotoriety("lasttarget");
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
<a name="uo-getnotoriety-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getnotoriety-uogetnotoriety--uogetnotoriety"></a>
#### `UO.GetNotoriety()` — `UO.GetNotoriety()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`](Runtime-Helpers-4.md#helper-417c2f66cdb83cef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietyany"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Any)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e3a4bb53caaf97e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietyinteger"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Integer)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](IT-Runtime-Helpers-2#helper-233922806957f2b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietystring"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(String)`

**Parametri:** `id` (Any/Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](IT-Runtime-Helpers-3#helper-3d1ad995edb94a90).
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](IT-Runtime-Helpers-2#helper-233922806957f2b4): `GetNotoriety(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpetscurrent"></a>
## UO.GetPetsCurrent

[Українська](UO-Topic-mobiles#uo-getpetscurrent) · [Русский](RU-UO-Topic-mobiles#uo-getpetscurrent) · [English](EN-UO-Topic-mobiles#uo-getpetscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetscurrent) · [Français](FR-UO-Topic-mobiles#uo-getpetscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-getpetscurrent) · [Español](ES-UO-Topic-mobiles#uo-getpetscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetscurrent) · [日本語](JA-UO-Topic-mobiles#uo-getpetscurrent) · [한국어](KO-UO-Topic-mobiles#uo-getpetscurrent)

<a name="uo-getpetscurrent-firme-c"></a>
### Firme C#

```csharp
int UO.GetPetsCurrent();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot di controllo degli animali domestici occupati.

<a name="uo-getpetscurrent-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getpetscurrent-valore-restituito"></a>
### Valore restituito

int - slot di controllo animali occupati, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-getpetscurrent-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Followers se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsCurrent/Followers segnala gli slot di controllo occupati dal suo stato type >= 3. Un animale domestico può occupare più slot; Le regole per le creature evocate e addomesticate sono stabilite dal server. Questo non è il numero di mobile visibili, non l'elenco degli animali domestici ID e non il numero di animali nelle vicinanze.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-getpetscurrent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getpetscurrent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetPetsCurrent();
UO.Print("GetPetsCurrent: " + Convert.ToString(result));
```

<a name="uo-getpetscurrent-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.GetPetsCurrent();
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

<a name="uo-getpetscurrent-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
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

<a name="uo-getpetscurrent-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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

        var current = UO.GetPetsCurrent();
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
<a name="uo-getpetscurrent-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getpetscurrent-uogetpetscurrent--uogetpetscurrent"></a>
#### `UO.GetPetsCurrent()` — `UO.GetPetsCurrent()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`](Runtime-Helpers-D.md#helper-de42215e00170610).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpetsmax"></a>
## UO.GetPetsMax

[Українська](UO-Topic-mobiles#uo-getpetsmax) · [Русский](RU-UO-Topic-mobiles#uo-getpetsmax) · [English](EN-UO-Topic-mobiles#uo-getpetsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetsmax) · [Français](FR-UO-Topic-mobiles#uo-getpetsmax) · [Italiano](IT-UO-Topic-mobiles#uo-getpetsmax) · [Español](ES-UO-Topic-mobiles#uo-getpetsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetsmax) · [日本語](JA-UO-Topic-mobiles#uo-getpetsmax) · [한국어](KO-UO-Topic-mobiles#uo-getpetsmax)

<a name="uo-getpetsmax-firme-c"></a>
### Firme C#

```csharp
int UO.GetPetsMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

<a name="uo-getpetsmax-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getpetsmax-valore-restituito"></a>
### Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-getpetsmax-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-getpetsmax-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getpetsmax-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.GetPetsMax();
UO.Print("GetPetsMax: " + Convert.ToString(result));
```

<a name="uo-getpetsmax-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
var maximum = UO.GetPetsMax();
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

<a name="uo-getpetsmax-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetPetsMax();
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

<a name="uo-getpetsmax-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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
        var maximum = UO.GetPetsMax();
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
<a name="uo-getpetsmax-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getpetsmax-uogetpetsmax--uogetpetsmax"></a>
#### `UO.GetPetsMax()` — `UO.GetPetsMax()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`](Runtime-Helpers-2.md#helper-285bed8c2820be8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isnpc-explicit"></a>
## UO.IsNPC

[Українська](UO-Topic-mobiles#uo-isnpc-explicit) · [Русский](RU-UO-Topic-mobiles#uo-isnpc-explicit) · [English](EN-UO-Topic-mobiles#uo-isnpc-explicit) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc-explicit) · [Français](FR-UO-Topic-mobiles#uo-isnpc-explicit) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc-explicit) · [Español](ES-UO-Topic-mobiles#uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc-explicit) · [日本語](JA-UO-Topic-mobiles#uo-isnpc-explicit) · [한국어](KO-UO-Topic-mobiles#uo-isnpc-explicit)

<a name="uo-isnpc-explicit-firme-c"></a>
### Firme C#

```csharp
int UO.IsNPC(object? objID);
```

Controlla il mobile caricato rispetto al serial passato esplicitamente.

<a name="uo-isnpc-explicit-parametri"></a>
### Parametri

- `objID` - Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. Solo IsNpc ha anche una forma senza argomenti registrati: viene utilizzato self.

<a name="uo-isnpc-explicit-valore-restituito"></a>
### Valore restituito

int 1 - caricato, non cancellato mobile. int 0 - un oggetto sconosciuto serial o un oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": anche il tuo personaggio e gli altri giocatori danno 1.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-isnpc-explicit-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Il gestore del gioco tratta IsNpc e IsNPC come varianti con lo stesso nome; nel codice sorgente C#, utilizza l'ortografia esatta della forma pubblica. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

In C# i caratteri del nome fanno distinzione tra maiuscole e minuscole: UO.IsNPC richiede un argomento; la forma UO.IsNpc() senza argomenti seleziona self. Entrambi i nomi controllano mobile, giocatori inclusi, piuttosto che esclusivamente NPC.

<a name="uo-isnpc-explicit-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isnpc-explicit-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="uo-isnpc-explicit-1-controlla-serial-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Controlla serial del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Questa forma C# richiede un argomento. Il proprio personaggio dà anche 1; Questo è un assegno mobile, non esclusivamente NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="uo-isnpc-explicit-2-seleziona-il-target-caricato-prima-di-leggere-le-coordinate---funzione-script"></a>
#### 2. Seleziona il target caricato prima di leggere le coordinate - funzione script

**Parametri e flusso di esecuzione:**

- Il seriale è preso da lasttarget. Le coordinate vengono lette solo se è presente mobile noto al client.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="uo-isnpc-explicit-3-confronta-personaggio-e-zaino---classe-scenario"></a>
#### 3. Confronta personaggio e zaino - Classe scenario

**Parametri e flusso di esecuzione:**

- Il personaggio che entra nel mondo è mobile e lo zaino è un oggetto. Il risultato si riferisce al momento della lettura locale.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isnpc-explicit-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](IT-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isnpc"></a>
## UO.IsNpc

[Українська](UO-Topic-mobiles#uo-isnpc) · [Русский](RU-UO-Topic-mobiles#uo-isnpc) · [English](EN-UO-Topic-mobiles#uo-isnpc) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc) · [Français](FR-UO-Topic-mobiles#uo-isnpc) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc) · [Español](ES-UO-Topic-mobiles#uo-isnpc) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc) · [日本語](JA-UO-Topic-mobiles#uo-isnpc) · [한국어](KO-UO-Topic-mobiles#uo-isnpc)

<a name="uo-isnpc-firme-c"></a>
### Firme C#

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
```

<a name="uo-isnpc-parametri"></a>
### Parametri

- `id` - Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. Solo IsNpc ha anche una forma senza argomenti registrati: viene utilizzato self.

<a name="uo-isnpc-valore-restituito"></a>
### Valore restituito

int 1 - caricato, non cancellato mobile. int 0 - un oggetto sconosciuto serial o un oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": anche il tuo personaggio e gli altri giocatori danno 1.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-isnpc-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Il gestore del gioco tratta IsNpc e IsNPC come varianti con lo stesso nome; nel codice sorgente C#, utilizza l'ortografia esatta della forma pubblica. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

<a name="uo-isnpc-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isnpc-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="uo-isnpc-1-metti-alla-prova-il-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Metti alla prova il tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La forma senza argomenti seleziona self. Il risultato 1/0 non è serial e non distingue NPC dal giocatore.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="uo-isnpc-2-distinguere-tra-mobile-oggetto-e-destinazione-sconosciuta---funzione-script"></a>
#### 2. Distinguere tra mobile, oggetto e destinazione sconosciuta - funzione script

**Parametri e flusso di esecuzione:**

- Preselezionare lasttarget. Per prima cosa viene controllato il caricamento dell'oggetto; la classificazione mobile non definisce la sua ostilità.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="uo-isnpc-3-leggi-i-risultati-noti-al-client-solo-dal-mobile---classe-script"></a>
#### 3. Leggi i risultati noti al client solo dal mobile - classe script

**Parametri e flusso di esecuzione:**

- I risultati di altre persone possono essere normalizzati dal server. Il controllo non richiede lo stato completo.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isnpc-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](IT-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](IT-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](IT-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](IT-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**Parametri:** `id` (Integer/String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](IT-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](IT-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-mobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Українська](UO-Topic-mobiles#uo-mobilecanberenamed) · [Русский](RU-UO-Topic-mobiles#uo-mobilecanberenamed) · [English](EN-UO-Topic-mobiles#uo-mobilecanberenamed) · [Deutsch](DE-UO-Topic-mobiles#uo-mobilecanberenamed) · [Français](FR-UO-Topic-mobiles#uo-mobilecanberenamed) · [Italiano](IT-UO-Topic-mobiles#uo-mobilecanberenamed) · [Español](ES-UO-Topic-mobiles#uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-mobilecanberenamed) · [日本語](JA-UO-Topic-mobiles#uo-mobilecanberenamed) · [한국어](KO-UO-Topic-mobiles#uo-mobilecanberenamed)

<a name="uo-mobilecanberenamed-firme-c"></a>
### Firme C#

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

Controlla il segno noto del client della capacità di rinominare mobile.

<a name="uo-mobilecanberenamed-parametri"></a>
### Parametri

- `mobID` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.

<a name="uo-mobilecanberenamed-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo IsRenamable. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-mobilecanberenamed-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

<a name="uo-mobilecanberenamed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-mobilecanberenamed-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="uo-mobilecanberenamed-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- Questa è l'ultima autorizzazione del server, ad esempio per un animale domestico. Il comando non rinomina l'oggetto e non garantisce che una successiva richiesta verrà accettata dal server.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mobilecanberenamed-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo IsRenamable. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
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

<a name="uo-mobilecanberenamed-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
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
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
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
<a name="uo-mobilecanberenamed-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**Parametri:** `mobID` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](IT-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-notoriety"></a>
## UO.Notoriety

[Українська](UO-Topic-mobiles#uo-notoriety) · [Русский](RU-UO-Topic-mobiles#uo-notoriety) · [English](EN-UO-Topic-mobiles#uo-notoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-notoriety) · [Français](FR-UO-Topic-mobiles#uo-notoriety) · [Italiano](IT-UO-Topic-mobiles#uo-notoriety) · [Español](ES-UO-Topic-mobiles#uo-notoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-notoriety) · [日本語](JA-UO-Topic-mobiles#uo-notoriety) · [한국어](KO-UO-Topic-mobiles#uo-notoriety)

<a name="uo-notoriety-firme-c"></a>
### Firme C#

```csharp
int UO.Notoriety();
```

Legge la reputazione del personaggio dal modello cliente.

<a name="uo-notoriety-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-notoriety-valore-restituito"></a>
### Valore restituito

int — 0=sconosciuto, 1=innocente, 2=alleato, 3=grigio, 4=criminale, 5=nemico, 6=assassino, 7=invulnerabile. Questo è un codice di stato, non hue, karma o fama. Sconosciuto mobile dà 0.

<a name="uo-notoriety-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-notoriety-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-notoriety-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="uo-notoriety-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La reputazione del personaggio è conservata in valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="uo-notoriety-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La reputazione del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-notoriety-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- Il cambiamento confrontato è la reputazione del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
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
<a name="uo-notoriety-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](Runtime-Helpers-3.md#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-petscurrent"></a>
## UO.PetsCurrent

[Українська](UO-Topic-mobiles#uo-petscurrent) · [Русский](RU-UO-Topic-mobiles#uo-petscurrent) · [English](EN-UO-Topic-mobiles#uo-petscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-petscurrent) · [Français](FR-UO-Topic-mobiles#uo-petscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-petscurrent) · [Español](ES-UO-Topic-mobiles#uo-petscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petscurrent) · [日本語](JA-UO-Topic-mobiles#uo-petscurrent) · [한국어](KO-UO-Topic-mobiles#uo-petscurrent)

<a name="uo-petscurrent-firme-c"></a>
### Firme C#

```csharp
int UO.PetsCurrent();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot di controllo degli animali domestici occupati.

<a name="uo-petscurrent-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-petscurrent-valore-restituito"></a>
### Valore restituito

int - slot di controllo animali occupati, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-petscurrent-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Followers se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsCurrent/Followers segnala gli slot di controllo occupati dal suo stato type >= 3. Un animale domestico può occupare più slot; Le regole per le creature evocate e addomesticate sono stabilite dal server. Questo non è il numero di mobile visibili, non l'elenco degli animali domestici ID e non il numero di animali nelle vicinanze.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-petscurrent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-petscurrent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="uo-petscurrent-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.PetsCurrent();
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

<a name="uo-petscurrent-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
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

<a name="uo-petscurrent-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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
<a name="uo-petscurrent-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-petscurrent-uopetscurrent--uopetscurrent"></a>
#### `UO.PetsCurrent()` — `UO.PetsCurrent()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-eca220c08b7a2a78).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-petsmax"></a>
## UO.PetsMax

[Українська](UO-Topic-mobiles#uo-petsmax) · [Русский](RU-UO-Topic-mobiles#uo-petsmax) · [English](EN-UO-Topic-mobiles#uo-petsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-petsmax) · [Français](FR-UO-Topic-mobiles#uo-petsmax) · [Italiano](IT-UO-Topic-mobiles#uo-petsmax) · [Español](ES-UO-Topic-mobiles#uo-petsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petsmax) · [日本語](JA-UO-Topic-mobiles#uo-petsmax) · [한국어](KO-UO-Topic-mobiles#uo-petsmax)

<a name="uo-petsmax-firme-c"></a>
### Firme C#

```csharp
int UO.PetsMax();
```

Aiuta a decidere in anticipo se il personaggio ha abbastanza spazio per la prossima creatura addomesticata o evocata. Followers mostra gli slot di controllo occupati, FollowersMax è il loro limite totale. Questo non è il numero di animali nelle vicinanze o il comando di movimento Follow.
Legge il contatore dello stato del tuo personaggio: slot massimi di controllo degli animali domestici.

<a name="uo-petsmax-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-petsmax-valore-restituito"></a>
### Valore restituito

int - slot massimi per il controllo degli animali domestici, 0..255 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-petsmax-comportamento"></a>
### Comportamento

- Ad esempio, 3 di 5 è occupato - lo slot 2 è libero. Il valore 4 può significare quattro creature per uno slot, una per quattro o qualche altra combinazione. Per una creatura a 2, lo slot di controllo “occupato < massimo” non è sufficiente: serve massimo - corrente >= 2. Il costo di una creatura specifica e il limite sono determinati dal server; non sostituire la costante 5 con FollowersMax.
- 0 non dimostra che l'animale sia smarrito, morto o rilasciato: potrebbe essere vuoto o lo stato non è stato ancora aggiornato. Un aumento del contatore è solo un ulteriore segnale di un cambio di controllo; non determina quale creatura viene addomesticata. Controlla anche i messaggi dal server e dall'animale stesso. Questi spazi non sono uguali ai posti nella stalla.
- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FollowersMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PetsMax/FollowersMax riporta il limite totale di slot consentito dal server dallo stato type >= 3, non gli slot liberi. Potrebbero esserci più slot occupati rispetto al limite. Considera la capacità libera come corrente massima, sostituendo il risultato negativo con 0. La squadra non rilascia nulla, non doma né invoca nulla.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-petsmax-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-petsmax-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="uo-petsmax-1-calcola-gli-slot-disponibili-prima-di-uscire---script-diretto"></a>
#### 1. Calcola gli slot disponibili prima di uscire - script diretto

**Parametri e flusso di esecuzione:**

- corrente - occupato, massimo - limite, freeSlots - differenza. Con un limite sconosciuto/zero o dati incoerenti, l'esempio termina senza affermare che lo spazio è libero. Il comando legge solo lo stato più recente, non richiede un nuovo aggiornamento.

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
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

<a name="uo-petsmax-2-controlla-la-capacità-prima-di-domare-gli-animali---funzione-script"></a>
#### 2. Controlla la capacità prima di domare gli animali - Funzione script

**Parametri e flusso di esecuzione:**

- Seleziona prima l'animale desiderato in modo che il suo ID sia in lasttarget. requiredSlots=2 - impostazione di esempio, sostituiscila con il costo effettivo di questa creatura sul tuo server. Se non c'è abbastanza spazio, il bersaglio non viene fissato e l'abilità non viene chiamata. Altrimenti, la coda del bersaglio viene preparata PRIMA del singolo argomento UseSkill("Animal Taming"). Avviare un tentativo non garantisce il successo: abilità, portata, addomesticabilità e risposta del server sono importanti.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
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

<a name="uo-petsmax-3-controllo-di-riutilizzo-per-creature-con-costi-diversi---classe-dello-scenario"></a>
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
<a name="uo-petsmax-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-petsmax-uopetsmax--uopetsmax"></a>
#### `UO.PetsMax()` — `UO.PetsMax()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-f40b6fb3331204e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rename"></a>
## UO.Rename

[Українська](UO-Topic-mobiles#uo-rename) · [Русский](RU-UO-Topic-mobiles#uo-rename) · [English](EN-UO-Topic-mobiles#uo-rename) · [Deutsch](DE-UO-Topic-mobiles#uo-rename) · [Français](FR-UO-Topic-mobiles#uo-rename) · [Italiano](IT-UO-Topic-mobiles#uo-rename) · [Español](ES-UO-Topic-mobiles#uo-rename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-rename) · [日本語](JA-UO-Topic-mobiles#uo-rename) · [한국어](KO-UO-Topic-mobiles#uo-rename)

<a name="uo-rename-firme-c"></a>
### Firme C#

```csharp
void UO.Rename(object? mobile, object? newName);
```

Richiede la modifica del nome del personaggio/animale domestico.

<a name="uo-rename-parametri"></a>
### Parametri

- `mobile` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `newName` - Testo fino a ToString; salvato come trasmesso.

<a name="uo-rename-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-rename-comportamento"></a>
### Comportamento

- L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, nome). API non controlla CanChangeName né modifica lo stesso Name locale.
- Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.

<a name="uo-rename-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-rename-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-rename-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la modifica del nome del personaggio/animale domestico.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, nome). API non controlla CanChangeName né modifica lo stesso Name locale.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rename-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-rename-uorenamemobile-newname--uorenameanyany"></a>
#### `UO.Rename(mobile, newName)` — `UO.Rename(Any,Any)`

**Parametri:** `mobile` (Any), `newName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-1#helper-1387a61308ce822c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](IT-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](IT-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-renamemobile"></a>
## UO.RenameMobile

[Українська](UO-Topic-mobiles#uo-renamemobile) · [Русский](RU-UO-Topic-mobiles#uo-renamemobile) · [English](EN-UO-Topic-mobiles#uo-renamemobile) · [Deutsch](DE-UO-Topic-mobiles#uo-renamemobile) · [Français](FR-UO-Topic-mobiles#uo-renamemobile) · [Italiano](IT-UO-Topic-mobiles#uo-renamemobile) · [Español](ES-UO-Topic-mobiles#uo-renamemobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-renamemobile) · [日本語](JA-UO-Topic-mobiles#uo-renamemobile) · [한국어](KO-UO-Topic-mobiles#uo-renamemobile)

<a name="uo-renamemobile-firme-c"></a>
### Firme C#

```csharp
void UO.RenameMobile(object? mobID, object? newName);
```

Richiede la modifica del nome del personaggio/animale domestico.

<a name="uo-renamemobile-parametri"></a>
### Parametri

- `mobID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `newName` - Testo fino a ToString; salvato come trasmesso.

<a name="uo-renamemobile-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-renamemobile-comportamento"></a>
### Comportamento

- L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, nome). API non controlla CanChangeName né modifica lo stesso Name locale.
- Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.

<a name="uo-renamemobile-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-renamemobile-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-renamemobile-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la modifica del nome del personaggio/animale domestico.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, nome). API non controlla CanChangeName né modifica lo stesso Name locale.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-renamemobile-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-renamemobile-uorenamemobilemobid-newname--uorenamemobileanyany"></a>
#### `UO.RenameMobile(mobID, newName)` — `UO.RenameMobile(Any,Any)`

**Parametri:** `mobID` (Any), `newName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-06692ce79f3865ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](IT-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
