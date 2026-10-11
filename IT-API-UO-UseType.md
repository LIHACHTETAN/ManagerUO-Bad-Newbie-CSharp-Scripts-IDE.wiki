[Українська](API-UO-UseType) · [Русский](RU-API-UO-UseType) · [English](EN-API-UO-UseType) · [Deutsch](DE-API-UO-UseType) · [Français](FR-API-UO-UseType) · [Italiano](IT-API-UO-UseType) · [Español](ES-API-UO-UseType) · [繁體中文](ZH-TW-API-UO-UseType) · [日本語](JA-API-UO-UseType) · [한국어](KO-API-UO-UseType)

# UO.UseType

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.UseType(object? arg0);
int UO.UseType(object? arg0, object? arg1);
int UO.UseType(object? arg0, object? arg1, object? arg2);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.UseType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Trova un elemento del graphic/type desiderato e lo applica. Ad esempio, bevi una pozione da uno zaino, apri uno zaino vicino o usa un oggetto da un contenitore selezionato. Questo comando non cerca né sposta il personaggio. Se un elemento richiede un ambito, l'obiettivo deve essere preparato separatamente.

## Parametri

- `type` — Grafica dell'articolo: numero o stringa esadecimale; ad esempio, 0x0F0C è un tipo di pozione curativa, 0x0E75 è uno zaino. Questo non è un carattere serial o body. Un numero negativo o 0xFFFF consente qualsiasi type; per un'azione significativa, è meglio graphic accurato.
- `ObjType` — Grafica dell'articolo: numero o stringa esadecimale; ad esempio, 0x0F0C è un tipo di pozione curativa, 0x0E75 è uno zaino. Questo non è un carattere serial o body. Un numero negativo o 0xFFFF consente qualsiasi type; per un'azione significativa, è meglio graphic accurato.
- `color` — Tonalità dell'elemento, predefinita - 1 (qualsiasi). Qualsiasi numero negativo o 0xFFFF rimuove il filtro; 0 sceglie l'oggetto non verniciato. Non la notorietà e non il colore del testo.
- `Color` — Tonalità dell'elemento, predefinita - 1 (qualsiasi). Qualsiasi numero negativo o 0xFFFF rimuove il filtro; 0 sceglie l'oggetto non verniciato. Non la notorietà e non il colore del testo.
- `container` — Predefinito -1: il tuo zaino e i sottocontainer caricati. "my" significa la stessa cosa. "backpack" o l'esplicito serial del contenitore specifica la radice dell'attraversamento ricorsivo. ground/"ground"/UO.Ground(), i numerici 0/1 denotano solo oggetti del mondo. Self non è sinonimo di backpack; utilizzare uno zaino esplicito. Un alias di oggetto sconosciuto/nullo può essere risolto come uno zaino: prima controlla il contenitore trasferito usando Exists.
- `distance` — Intervallo geometrico massimo X/Y, non la lunghezza del percorso. L'argomento predefinito o negativo è FindDistance. 0 significa la stessa cella. Per gli oggetti in un contenitore, il cliente tiene conto della distanza dal proprietario.
- `nearest` — Predefinito true: seleziona la cosa più vicina, se uguale, quella più piccola serial. false: trovato per primo nell'attraversamento senza ordinamento. Non il numero di articoli o la modalità di esecuzione.
- `maxZ` — Massima differenza assoluta tra l'altezza del mondo Z e il personaggio. L'argomento predefinito o negativo è FindVertical. 0 richiede la stessa Z. Per l'oggetto nella borsa viene utilizzata l'altezza del contenitore esterno a terra o il carattere del proprietario; le coordinate Gump interne non sono considerate coordinate mondiali. Questo è un filtro di altezza, non un controllo della pedonabilità o della linea di vista.

## Valore restituito

int - serial dell'articolo per il quale viene chiamato UseObject; 0 se non ci sono corrispondenze. Anche la registrazione con ReturnKind object? in realtà restituisce un numero. Questo non è true/false o conferma d'uso da parte del server: controlla used != 0 anziché used == true. Affinché l'effetto abbia esito positivo, è necessario un controllo separato dello stato, del contenuto o del registro.

## Comportamento

- Da 1 a 6 argomenti. Per impostare l'intervallo, specificare anche colore e contenitore. Per specificare maxZ, completare tutte e sei le posizioni. Array type, maschera tramite | e obiettivi aggiuntivi non sono accettati da questo comando.
- Le forme regolari con int/string e le forme estese utilizzano CompactUseType: solo elementi, Ignore, distanza e altezza; i contenitori vengono attraversati in modo ricorsivo sul contenuto già caricato. Il contenitore di caricamento non si apre automaticamente. FindItem/FindCount/GetFoundItems non vengono aggiornati da questo ramo.
- L'altezza dei proprietari e dei contenitori condivisi viene calcolata una volta per chiamata per evitare di ripetere l'attraversamento per ogni stack. Una catena di contenitori circolare o eccessivamente profonda (collegamenti 128 senza radice trovata) non viene utilizzata come corrispondenza di altezza.
- Mantiene una registrazione compatibile comune di due object?: instrada una chiamata al bridge.UseType utilizzando FindType sullo zaino, aggiornando Trova* e selezionando il primo risultato. Per una forma compatta prevedibile, utilizzare int/string anziché conversioni implicite di tipi di valore inappropriati.
- UseObject invia un'azione di lancio, ma il comando non attende il bersaglio, la guarigione, il bere, l'apertura di una finestra o il guasto del server. L'intervallo di ricerca non estende l'intervallo di utilizzo consentito dal server.
- Se non c'è corrispondenza, il modulo compatto stampa il messaggio e restituisce 0. Se non è presente alcun carattere/collegamento, il risultato non deve essere considerato permesso di agire. Per ID preciso utilizzare [UO.UseObject](IT-API-UO-UseObject).

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Applica una pozione curativa da uno zaino - sceneggiatura diretta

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

### 2. Apri lo zaino più vicino a terra entro due celle - funzione script

**Parametri e flusso di esecuzione:**

- 0x0E75 — type di uno zaino, -1 — qualsiasi hue, ground — oggetti del mondo. 2 - celle X/Y, true - più vicine, 4 - differenza Z. Restituzione bagaglio — ID. L'accesso ai contenuti è determinato dal server; la squadra non ritira lo zaino.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Utilizza un oggetto da un contenitore preselezionato - classe di scenario

**Parametri e flusso di esecuzione:**

- itemType — graphic cose, fonte — contenitore serial separato. L'aiutante restituisce serial/0 come UseType. Anche un oggetto trovato può essere impedito dal server di essere utilizzato da qualcun altro o da un contenitore remoto.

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
