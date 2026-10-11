[Українська](API-UO-MoveItems) · [Русский](RU-API-UO-MoveItems) · [English](EN-API-UO-MoveItems) · [Deutsch](DE-API-UO-MoveItems) · [Français](FR-API-UO-MoveItems) · [Italiano](IT-API-UO-MoveItems) · [Español](ES-API-UO-MoveItems) · [繁體中文](ZH-TW-API-UO-MoveItems) · [日本語](JA-API-UO-MoveItems) · [한국어](KO-API-UO-MoveItems)

# UO.MoveItems

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.MoveItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Trasferisce tutti gli oggetti idonei direttamente da un contenitore all'altro o a terra. Gli elementi sono selezionati da graphic e hue; ogni stack viene trasferito interamente. Si tratta di trasportare oggetti, non di camminare con il personaggio o di attivare interattivamente MassMove.

## Parametri

- `Container` — Numero seriale del contenitore di origine, ad esempio backpack, "backpack", nome AddObject o esadecimale-ID. Il contenuto deve essere già scaricato. 0 non è una fonte valida; ground non seleziona le cose intorno al personaggio. Per uno zaino, usa backpack anziché self.
- `ItemsType` - Elemento grafico, ad esempio 0x0EED - oro. Non le cose ID e non il corpo mobile. Numero negativo o 0xFFFF - tutti i tipi. La maschera array/tipo non è accettata.
- `ItemsColor` — Tonalità delle cose. -1 (o altro numero negativo) e 0xFFFF - qualsiasi; 0 - solo hue 0. Non serial e non notorietà.
- `MoveIntoID` — Seriale del contenitore di destinazione o alias dell'oggetto. Per il tuo zaino - backpack. Per la terra - il numero 0 (anche ground/"ground"/UO.Ground()). La fonte e la destinazione devono essere diverse. -1 non è l'abbreviazione di backpack in questo comando. Self - serial mobile invece di sostituire automaticamente il suo zaino.
- `X` — Per un contenitore diverso da zero, la posizione ALL'INTERNO del suo gump; -1,-1 lascia il posizionamento al server. A terra - coordinate mondiali 0..65535, entrambe sono obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `Y` — Per un contenitore diverso da zero, la posizione ALL'INTERNO del suo gump; -1,-1 lascia il posizionamento al server. A terra - coordinate mondiali 0..65535, entrambe sono obbligatorie e non negative. Non i pixel dello schermo del mondo di gioco e non il punto finale del percorso.
- `Z` — Altezza del mondo quando steso a terra; utilizzare l'altitudine effettiva del sito (intervallo di protocollo -128..127). Nell'esempio del contenitore, indicare 0. Questo non è un indice del livello dell'attrezzatura.
- `DelayMS` - Ritardo tra le richieste accettate in millisecondi. In realtà, max(GrabDelay, max(0, DelayMS)); c'è anche un'attesa dopo l'ultimo trasferimento inviato. 350 non significa elementi 350 e non garantisce la conferma in 350 ms.

## Valore restituito

Registrazione object? in realtà restituisce int 1/true se viene accettata almeno una richiesta di trasferimento, altrimenti 0/false. Questo non è un numero di elementi o una garanzia che TUTTE le corrispondenze verranno trasferite. Controlla il contenuto dopo che il server ha risposto. Una cancellazione di emergenza interrompe la procedura e non è necessario restituire false.

## Comportamento

- Sono richiesti tutti gli otto argomenti. Un elenco di figli diretti del contenitore originale viene creato una volta; Non esiste attraversamento ricorsivo. Una volta inclusa nell'elenco, la borsa viene spostata come un unico articolo insieme al suo contenuto, anziché essere disimballata.
- Prende l'intero stack attuale di ogni partita. Il limite al numero di articoli o unità non viene impostato da questo comando; per tali scenari vedere [UO.MassMove](IT-API-UO-MassMove). Ignore non viene utilizzato come filtro aggiuntivo per questo campione.
- Prima di ogni azione, ricontrolla che l'articolo sia ancora nel suo contenitore originale. Il divieto di annidare un contenitore in se stesso/discendente e l'indisponibilità dell'articolo potrebbero comportare un salto. Una coda non è una transazione: le azioni già inviate non vengono ripristinate.
- Se source=0, sorgente/destinazione identica o terra con X/Y negativi, restituisce 0 e segnala un errore. Il server determina la risoluzione, la portata, la capacità e il risultato finale. Non eseguire contemporaneamente altre operazioni con gli oggetti sollevati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Raccogli l'oro dal forziere selezionato in uno zaino - sceneggiatura diretta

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

### 2. Posiziona le bende nella posizione specificata della gengiva toracica - funzione script

**Parametri e flusso di esecuzione:**

- 0x0E21 - bende, non il corpo umano. backpack è la fonte, la destinazione è serial del baule. Tutte le partite sono dirette ad un punto 30,40; il server può unire gli stack o modificare la posizione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Posiziona tutte le pile diritte del type selezionato fianco a fianco sul terreno - classe dello scenario

**Parametri e flusso di esecuzione:**

- itemType specifica la tipologia, non la quantità; tutte le sue pile diritte vengono trasportate in uno zaino. X+1/Y/Z è un esempio di punto adiacente alla stessa altezza: per una pendenza/muro selezionare la coordinata corretta. Per la modalità mondiale è richiesta l'assegnazione 0. true indica solo una richiesta accettata, non uno zaino liberato.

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
