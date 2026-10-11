[Українська](API-UO-LastTargetY) · [Русский](RU-API-UO-LastTargetY) · [English](EN-API-UO-LastTargetY) · [Deutsch](DE-API-UO-LastTargetY) · [Français](FR-API-UO-LastTargetY) · [Italiano](IT-API-UO-LastTargetY) · [Español](ES-API-UO-LastTargetY) · [繁體中文](ZH-TW-API-UO-LastTargetY) · [日本語](JA-API-UO-LastTargetY) · [한국어](KO-API-UO-LastTargetY)

# UO.LastTargetY

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.LastTargetY();
```

Legge la coordinata Y salvata quando è stato selezionato l'ultimo target.

## Parametri

Non ci sono parametri.

## Valore restituito

int è la coordinata Y salvata, non un pixel dello schermo. Prima/dopo Cancella o per un oggetto sconosciuto - 0; è accettabile anche la coordinata reale 0. Non è bool. Per terra/statico funziona anche con LastTarget()=0.

## Comportamento

- Nessun parametro. Non accende il mirino, non seleziona un nuovo bersaglio, non attacca né invia pacchetti. LastTarget è diverso da LastAttack e LastStatus. La scelta normale self non sostituisce l'ultimo bersaglio; un ClientMarkChar esplicito può cambiarlo.
- A SetEntity vengono conservate le Entità conosciute.X/Y; per un articolo in un contenitore, queste potrebbero essere le coordinate del contenuto. SetLand/SetStatic salva il mondo X/Y del punto selezionato. Il successivo spostamento/rimozione dell'oggetto non modifica le coordinate salvate. Per la posizione attuale usa GetX/GetY(serial).
- Registrazione chiara e World.Clear, anche quando gli script vengono salvati. L'ignoto serial in un contesto esplicito non eredita i precedenti X/Y: diventano 0. Ciò non garantisce che la destinazione esista sul server.
- Leggere serial e X/Y con comandi separati non è atomico. Per l'oggetto target LastTile memorizza la rete X/Y=65535; questa non è una posizione dell'oggetto salvata. Per terra/statico LastTile(1)/(2) leggi selezionato X/Y. lasttarget senza parentesi è un valore live integrato a meno che non venga sovrascritto da una variabile.
- Chiamate World.Clear ClearWorldState: reimposta la richiamata attiva, la destinazione salvata e il pacchetto di riproduzione. Un normale ripristino salva la cronologia. Interno TargetLast invia il pacchetto memorizzato solo al server di destinazione attivo; senza cronologia o per una richiamata locale, non invia nulla e salva la destinazione. Una richiamata del client attivo riceve null una volta come annullamento: ClientTargetResponsePresent diventa 1 quando la risposta è vuota. Una selezione completata non viene nuovamente notificata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi il valore memorizzato: script diretto

**Parametri e flusso di esecuzione:**

- valore è l'unico risultato del comando; HEX mostra ID, Converti.ToString è la coordinata. La chiamata non seleziona nulla.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Confronta la posizione salvata e quella corrente - funzione script

**Parametri e flusso di esecuzione:**

- id: salvato serial. Exists verifica la presenza di un oggetto prima di GetX/GetY. Le coordinate salvate e quelle attuali potrebbero differire. Con serial=0 l'esempio stampa il punto selezionato, ma 0 stesso non prova che il punto sia stato selezionato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Assistente completo ReadTargetValue - Classe di script

**Parametri e flusso di esecuzione:**

- minimo/massimo specifica l'intervallo accettabile del risultato dell'assistente, non i parametri API. L'assistente è completamente definito; -1 è il segnale di uscita dal raggio d'azione. Per ID, il controllo memorizza qualsiasi serial diverso da zero, incluso il bit più significativo, anziché l'intervallo.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
