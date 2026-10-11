[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

Seleziona un bersaglio di combattimento adatto e lo passa al gestore dell'attacco. I filtri limitano i caratteri accettabili; personalizzato classMask imposta la priorità dell'attrezzatura e della classe, la scelta più vicina all'interno di una classe.

## Parametri

- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerabile. Il numero indica uno stato; "5|6" o un array di numeri - uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "qualsiasi", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona il nemico invece di selezionare automaticamente qualsiasi NPC/mostro; i valori effettivi dipendono dal server.
- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `body` - Grafica del corpo del personaggio/NPC, non ID di un personaggio specifico e non type dell'armatura indossata. Un numero, una stringa esadecimale, la stringa "0x0190|0x0191" o un array di numeri. 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. La maschera unisce entrambi i corpi. L'elenco non include automaticamente altre razze, fantasmi o trasformazioni; tabella dei tipi di corpo grafico standard. Un numero negativo (-1 per impostazione predefinita), 0xFFFF, "qualsiasi", una stringa vuota o un solo array vuoto - qualsiasi corpo. Il testo sconosciuto senza un numero valido produce un risultato vuoto.
- `maxZ` — Massimi addominali (Z del bersaglio - Z del proprio personaggio), inclusi, in unità Z del mondo. Questo non è il numero di piani o di celle X/Y. maxZ=4 con il giocatore Z 10 consente il bersaglio Z 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene preso UO.FindVertical(). Sulle scale, una Z uguale può eliminare il bersaglio desiderato. Anche una piccola differenza in Z non dimostra l'accessibilità del pavimento.
- `nearest` - true/1 seleziona il carattere corrispondente più vicino per impostazione predefinita; la stessa distanza è consentita dal serial più piccolo. false/0 mantiene il primo oggetto corrispondente nell'ordine dell'elenco dei clienti, non seleziona quello più lontano. Con classMask si applica prima la priorità di classe e poi la distanza intraclasse.
- `color` — Tonalità di mobile stesso: int o stringa numerica/esadecimale. Numero negativo (-1 per impostazione predefinita) e 0xFFFF - qualsiasi hue; 0 è esattamente hue 0 e non un valore qualsiasi. Non il colore della striscia della notorietà o la tonalità dei vestiti. Questo parametro non controlla il colore del capo indossato.
- `classMask` — Nomi di regole predefinite da UO.SetClassMask nello stesso runtime dello script. Ad esempio, "DTMH|hunter|spare" - priorità da sinistra a destra; è consentito anche un array di stringhe. Qualsiasi nome, il caso non è importante. Separatori di riga: |, virgola o ;. Qualsiasi nome sconosciuto/elemento vuoto all'interno dell'elenco deseleziona l'intera selezione: risultato 0, nessun attacco. Questa non è una maschera di bit numerica: 7 non significa tre classi. Un argomento mancante, -1, "-1", "any", "all" o una stringa vuota disabilita separatamente il filtro della classe. Mago/Carro armato/Arciere non sono integrati: senza registrare tali regole, non ci saranno partite.
- `aliveOnly` - true/1 esclude i cellulari con IsDead != 0; false/0 non aggiunge questa condizione per impostazione predefinita. Non confrontare HP con zero, non cercare oggetti cadaveri e non garantire che l'obiettivo rimanga in vita dopo essere stato evocato.
- `visibleOnly` - true/1 richiede IsVisible=1 secondo lo stato attuale di ClassicUO; false/0 non aggiunge una condizione per impostazione predefinita. Questa è la visibilità dell'oggetto caricato per il client, non un controllo della linea di vista/muro. Per il controllo geometrico è presente un UO.CheckLOS separato con coordinate; il server potrebbe ancora rifiutare l'azione.

## Valore restituito

int - serial selezionato mobile, o 0 quando non c'è un target adatto o classMask non è valido. Questa non è una bandiera 1/0, non una body/type, non una distanza o una conferma di uno strike. Controlla il nemico!= 0; nemico == true non è valido in C#: int non è paragonabile a bool. Se ID è diverso da zero, il gestore ClassicUO può ancora mostrare la conferma dell'attacco Innocente; il server può rifiutare l'azione.

## Comportamento

- Ricerca locale: solo cellulari già scaricati. Ignore viene preso in considerazione; self è escluso, ad eccezione dell'esplicito includeSelf=true nei comandi che lo supportano. I contenitori e gli oggetti non sono mobili.
- Le condizioni si applicano insieme (AND). Le alternative valide all'interno di body/notorietà sono combinate tramite OR. La ricerca non cambia FindItem, FindCount e GetFoundItems.
- In body/notorietà, la maschera con numeri validi utilizza questi: "any|5" la limita ancora a 5. Gli elementi vuoti/non validi accanto ai numeri validi vengono ignorati. Per nessuna restrizione, passa -1 separatamente. Non portare questa regola a classMask: il nome della classe sconosciuta rifiuta l'intero elenco.
- Le squadre non aprono un'area del mondo, non corrono verso la meta e non controllano la percorribilità del percorso. Tra la selezione e l'elaborazione del server, lo stato del mondo può cambiare.
- La trasmissione di true e 1 è equivalente anche per i flag, false e 0. Anche altri numeri diversi da zero si convertono in true, ma 8/9 non sono modalità separate; usa chiaro true/false.
- Il nome è un'etichetta personalizzata, non una professione di server. Puoi chiamare la regola DTMH, my_group o qualsiasi altra parola. Il motore non determina le abilità/classi sul server in base al nome del personaggio.
- Se richiesto, un type o un array piatto significa almeno una cosa dall'elenco. Un array di gruppi significa: hai bisogno di almeno una cosa da CIASCUN gruppo. Ad esempio, [cuoio, doghe] richiede pelle E un bastone. Si tratta di un insieme di alternative e non di un obbligo di indossare l'intero guardaroba elencato.
- Qualsiasi oggetto indossato da Proibito esclude il personaggio da questa regola, anche se vengono soddisfatti quelli richiesti. La pelle più una catena vietata non supera la regola della pelle. Altre regole continuano a essere testate.
- Vengono conteggiati solo gli oggetti caricati indossati sugli strati 1..24 ad eccezione dello zaino 21. Il contenuto dello zaino/baule, della montatura 25, del caricatore 26..28 e della sponda 29 non è considerato abbigliamento. Confronta graphic/type; Le cose serial, nome e hue non vengono utilizzate qui.
- L'elenco non corrisponde senza l'attrezzatura adeguata caricata. L'assenza di un articolo proibito nei dati locali non dimostra la sua assenza sul server se il server non ha ancora inviato l'apparecchiatura. Il client non indovina i dati nascosti.
- Le regole appartengono a uno script runtime, comprese le sue funzioni e Include; non vengono trasferiti ad altri lanci indipendenti e non vengono salvati nel profilo. Quando si ricomincia, definirli nuovamente, ad esempio mediante la procedura di configurazione generale. Un SetClassMask ripetuto sostituisce la regola con lo stesso nome, solo dopo che i nuovi dati sono stati completamente verificati.
- Gli array vengono copiati durante la registrazione. La modifica dell'array originale non cambia la regola: ripeti SetClassMask. Le regole di corrispondenza multiple vengono risolte in base all'ordine dei nomi in classMask. Non esistono tabelle standard per l'abbigliamento del server.
- Sono supportati gli argomenti posizionali 1..9. Puoi saltare la coda; per impostare classMask devono essere passati i primi sei argomenti. Utilizza il nome var per vedere il significato di ciascuna posizione.
- Viene selezionato un bersaglio e l'attacco viene inviato una volta. Questo non è un ciclo di combattimento automatico. Senza classMask il filtro dell'attrezzatura e la lettura degli articoli non vengono eseguiti.
- Prima i filtri generali, poi la priorità da sinistra a destra, poi quella più vicina. neighbor=false mantiene ancora la priorità della classe, ma all'interno della prima classe corrispondente seleziona il primo mobile nell'elenco dei client.
- Il vecchio tentativo di cercare una sottostringa in un nome/titolo è stato sostituito dalle regole dell'equipaggiamento. Sposta tali script in un SetClassMask esplicito; Il nome del personaggio non lo identifica più come una classe specifica.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nemico più vicino in cinque celle: forma breve - scrittura diretta

**Parametri e flusso di esecuzione:**

- body=-1, maxZ=FindVertical(), più vicino=true, colore=-1, classMask disabilitato, aliveOnly=false, visibleOnly=false. Per essere sicuri di escludere le persone morte, utilizza il modulo completo sottostante.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Solo dati corpi e stessa altezza: tutte le bandiere senza classi - funzione script

**Parametri e flusso di esecuzione:**

- maxZ=0 è utile per confronti rigorosi di altezza, ma potrebbe tagliare il bersaglio sul gradino. visibleOnly non controlla il muro. Tutti e nove gli argomenti sono firmati; restituisce ID, non true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. I tuoi nomi, le tue cose e l'ordine di attacco: classe dello scenario

**Parametri e flusso di esecuzione:**

- DTMH viene selezionato per primo; solo se non ci sono DTMH - pesanti adatti, allora cacciatore. DTMH sulle celle 10 ha la priorità su quelle pesanti sulle celle 2. Per invertire l'ordine, cambiare la riga classMask. Dei due DTMH viene selezionato quello più vicino.
- Gear è una funzione utente completamente ridotta C#, non un comando separato UO. I due array in Gear(leather, staves) formano due gruppi obbligatori. L'aggiunta di una tipologia alla pelle amplia le alternative; non richiede di indossare due articoli in pelle.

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. più vicino=false: il primo nell'elenco, non il più lontano - script diretto

**Parametri e flusso di esecuzione:**

- 10 è il raggio, 4 è la differenza Z consentita, entrambi -1 dopo il colore di disabilitazione della bandiera e classMask. L'ordine dell'elenco dei clienti non è garantito tra gli aggiornamenti mondiali. Per una prossimità prevedibile, utilizzare true.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Riordina gruppi utenti - Funzione script

**Parametri e flusso di esecuzione:**

- Cambia solo l'ordine delle etichette: non è necessario aggiungere nuove tabelle o nomi di abbigliamento al cliente. Per evitare il fallback su uno pesante, rimuovilo dalla priorità.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
