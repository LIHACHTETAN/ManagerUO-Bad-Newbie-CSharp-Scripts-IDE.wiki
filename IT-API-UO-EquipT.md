[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## Parametri

- `layer` — Livello attrezzatura. La linea "Rhand" è la mano destra (1), "Lhand" è la mano sinistra (2); è accettabile anche un numero numerico. Tutti i nomi riconosciuti sono elencati nella tabella dei livelli. La stringa "1" non sostituisce il numero 1: un nome di stringa sconosciuto causa un errore. Seleziona il livello attuale dell'oggetto stesso: il comando non cambia il suo slot valido.
- `type` - Un oggetto graphic, ad esempio 0x0F51 - un pugnale. Non è serial di una cosa particolare e non graphic di un corpo mobile. Un numero o una stringa esadecimale numerica. Il colore non è specificato: viene cercato qualsiasi hue; la ricerca include ricorsivamente i sottocontenitori caricati nello zaino. -1/0xFFFF poiché le ricerche con caratteri jolly qui sono praticamente inutili per la scelta delle armi: verrà presa la prima cosa che potrebbe non corrispondere al layer.

## Valore restituito

void: questo modulo C# non restituisce un valore. Non assegnare la sua chiamata a una variabile e non usarla in if. Per verificare l'accettazione di una richiesta con due argomenti interi, utilizzare UO.Equipt. In entrambi i casi, controllare l'effettiva attrezzatura dopo che il server ha risposto tramite ObjAtLayer e GetType.

## Comportamento

- Entrambi gli argomenti sono obbligatori. Prima FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; Non esiste una scelta separata per qualità, hue o nome.
- Il cliente controlla la bandiera indossabile, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se manca un articolo, il modulo void visualizza il messaggio Nessun articolo trovato; la forma numerica restituisce 0. Se devi selezionare un elemento specifico per colore/serial, utilizza FindType e Equip separati. [UO.Equip](IT-API-UO-Equip) prende ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Equipaggia il pugnale in base al nome del livello di stringa: script diretto

**Parametri e flusso di esecuzione:**

- La linea Rhand seleziona il livello di destra. Il pugnale deve essere accessibile in uno zaino carico. Qualsiasi colore; il numero di argomenti è sempre due.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Gestire l'errore del modulo numero: funzione dello script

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

### 3. Funzione completa: indossa e attendi la classe di scenario type desiderata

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
