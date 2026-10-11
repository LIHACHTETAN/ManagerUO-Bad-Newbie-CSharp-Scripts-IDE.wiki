[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Solleva un elemento specifico sul cursore; un modulo separato a quattro argomenti trascina il mouse in una finestra di Windows.

## Parametri

- `id` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `amount` — Numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. Se assente, equivale a 0.
- `timeout` - Terzo argomento opzionale: attende il Picking osservato fino al numero specificato di millisecondi; l'impostazione predefinita è 0. Un valore negativo è equivalente a 0.
- `fromX` — Solo formato quattro int: la X iniziale del mouse nei pixel della finestra del client.
- `fromY` - Mouse iniziale Y nei pixel della finestra del client.
- `toX` — La X finale del mouse in pixel.
- `toY` — La Y finale del mouse in pixel.

## Valore restituito

Con argomenti 1..3 int: 1 — la richiesta di sollevamento è stata accettata dal cliente (con timeout>0 è stato osservato anche un cursore occupato); 0 — sollevamento rifiutato o timeout scaduto. Con quattro argomenti null: nessun valore restituito. Questo non è un elemento ID.

## Comportamento

- Per il trasferimento del gioco, la forma preferita è id[,importo[,timeout]] seguito da DropItem o un singolo MoveItem.
- Il modulo fromX/fromY/toX/toY utilizza gli eventi del mouse di Windows: sposta, premi, sposta, rilascia. Non ha alcuna conferma da parte del server e dipende dal contenuto/focus effettivo della finestra.
- Un cursore occupato non equivale a un trasferimento riuscito alla destinazione. La cattura e il rilascio sono azioni separate.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Raccogli l'intera pila e mettila nello zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- bottino: da serial a AddObject. importo=0 indica l'intero stack; -1/-1 imposta la posizione automatica nel gump.
- DropItem termina di acquisire lo stesso runtime. Uno significa che è stata inviata la richiesta, non la conferma del server.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Prendi parte allo stack con funzione script di attesa limitata

**Parametri e flusso di esecuzione:**

- quantità=10 — fino a dieci unità di una pila; timeout=500ms.
- 44/55 - coordinate all'interno dello zaino, non sulla mappa. Se l'oggetto non può essere preso, DropItem non viene chiamato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla le mani occupate prima della lezione di presa - script

**Parametri e flusso di esecuzione:**

- Un argomento Drag indica l'intero stack e timeout=0.
- Picking controlla il cursore condiviso del client. Non eseguire due migrazioni indipendenti contemporaneamente.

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
}
```

### 4. Quattro coordinate del mouse: script diretto

**Parametri e flusso di esecuzione:**

- Questi sono i pixel della finestra: inizio (100,120), fine (260,180). Non c'è serial, importo o timeout.
- Utilizzare solo quando gli elementi richiesti si trovano in questi luoghi; Per gli oggetti, l'indirizzamento tramite serial è più affidabile.

```csharp
UO.Drag(100, 120, 260, 180);
```
