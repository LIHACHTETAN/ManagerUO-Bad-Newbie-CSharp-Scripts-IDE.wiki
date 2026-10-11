[Українська](API-UO-GetMobiles) · [Русский](RU-API-UO-GetMobiles) · [English](EN-API-UO-GetMobiles) · [Deutsch](DE-API-UO-GetMobiles) · [Français](FR-API-UO-GetMobiles) · [Italiano](IT-API-UO-GetMobiles) · [Español](ES-API-UO-GetMobiles) · [繁體中文](ZH-TW-API-UO-GetMobiles) · [日本語](JA-API-UO-GetMobiles) · [한국어](KO-API-UO-GetMobiles)

# UO.GetMobiles

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? arg0);
dynamic UO.GetMobiles(object? arg0, object? arg1);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Ottiene un array ID di caratteri caricati corrispondenti/NPC. È necessario quando lo script deve controllare diversi target, selezionarne uno proprio, calcolare l'ambiente o aggiungere la propria condizione prima di un'azione.

## Parametri

- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `notoriety` — Relationship status to the character received from the server: 0 — unknown, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 - Invulnerabile. Il numero indica uno stato; "5|6" o un array di numeri - uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "qualsiasi", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona il nemico invece di selezionare automaticamente qualsiasi NPC/mostro; i valori effettivi dipendono dal server.
- `body` - Grafica del corpo del personaggio/NPC, non ID di un personaggio specifico e non type dell'armatura indossata. Un numero, una stringa esadecimale, la stringa "0x0190|0x0191" o un array di numeri. 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. La maschera unisce entrambi i corpi. L'elenco non include automaticamente altre razze, fantasmi o trasformazioni; tabella dei tipi di corpo grafico standard. Un numero negativo (-1 per impostazione predefinita), 0xFFFF, "qualsiasi", una stringa vuota o un solo array vuoto - qualsiasi corpo. Il testo sconosciuto senza un numero valido produce un risultato vuoto.
- `maxZ` — Massimi addominali (Z del bersaglio - Z del proprio personaggio), inclusi, in unità Z del mondo. Questo non è il numero di piani o di celle X/Y. maxZ=4 con il giocatore Z 10 consente il bersaglio Z 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene preso UO.FindVertical(). Sulle scale, una Z uguale può eliminare il bersaglio desiderato. Anche una piccola differenza in Z non dimostra l'accessibilità del pavimento.
- `nearest` - true/1 ordina l'array da vicino a lontano, quindi per serial se uguale. false/0 preserva l'ordine del cliente per impostazione predefinita. Questo non è un raggio aggiuntivo o la selezione di un oggetto.
- `includeSelf` - true/1 consente di abilitare self se tutti gli altri filtri e Ignore lo consentono. false/0 esclude self per impostazione predefinita. L'inclusione non garantisce la presenza di self nel risultato.
- `aliveOnly` - true/1 esclude i cellulari con IsDead != 0; false/0 non aggiunge questa condizione per impostazione predefinita. Non confrontare HP con zero, non cercare oggetti cadaveri e non garantire che l'obiettivo rimanga in vita dopo essere stato evocato.
- `visibleOnly` - true/1 richiede IsVisible=1 secondo lo stato attuale di ClassicUO; false/0 non aggiunge una condizione per impostazione predefinita. Questa è la visibilità dell'oggetto caricato per il client, non un controllo della linea di vista/muro. Per il controllo geometrico è presente un UO.CheckLOS separato con coordinate; il server potrebbe ancora rifiutare l'azione.

## Valore restituito

Array<int> - serial cellulari. Un array vuoto significa che non ci sono corrispondenze; controlla ArrayLength prima degli obiettivi[0]. Non body/type, non totale HP, non 1/0. La forma senza argomenti si applica ancora FindDistance/FindVertical/Ignore ed esclude self.

## Comportamento

- Ricerca locale: solo cellulari già scaricati. Ignore viene preso in considerazione; self è escluso, ad eccezione dell'esplicito includeSelf=true nei comandi che lo supportano. I contenitori e gli oggetti non sono mobili.
- Le condizioni si applicano insieme (AND). Le alternative valide all'interno di body/notorietà sono combinate tramite OR. La ricerca non cambia FindItem, FindCount e GetFoundItems.
- In body/notorietà, la maschera con numeri validi utilizza questi: "any|5" la limita ancora a 5. Gli elementi vuoti/non validi accanto ai numeri validi vengono ignorati. Per nessuna restrizione, passa -1 separatamente. Non portare questa regola a classMask: il nome della classe sconosciuta rifiuta l'intero elenco.
- Le squadre non aprono un'area del mondo, non corrono verso la meta e non controllano la percorribilità del percorso. Tra la selezione e l'elaborazione del server, lo stato del mondo può cambiare.
- La trasmissione di true e 1 è equivalente anche per i flag, false e 0. Anche altri numeri diversi da zero si convertono in true, ma 8/9 non sono modalità separate; usa chiaro true/false.
- Sono supportati gli argomenti posizionali 0..8. classMask e colore non sono presenti in questo comando; non riportare qui l'ordine degli argomenti AttackNearest.
- Array - istantanea ID. Il bersaglio potrebbe scomparire in seguito; ricontrolla Exists se c'è stata un'attesa tra la ricerca e l'azione. Niente attacca da solo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Seleziona l'alleato più vicino e abilita il seguente script diretto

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

### 2. Conta i bersagli pericolosi e seleziona un'azione in base al loro numero - funzione script

**Parametri e flusso di esecuzione:**

- Qui neighbor=false è appropriato: il contatore è importante. ArrayLength è il numero di cellulari, non il numero di elementi nella pila. Alarm stampa un avviso nel registro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Elenco sulla stessa cella e altezza incluso se stesso: classe di script

**Parametri e flusso di esecuzione:**

- distanza=0 - identico X/Y, maxZ=0 - identico Z. body is limited to two graphic. includeSelf=true consente self, ma deve comunque corrispondere a body e aliveOnly. L'esempio riporta altri personaggi sulla stessa casella.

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
