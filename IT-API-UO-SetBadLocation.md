[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Aggiunge X/Y all'elenco delle celle proibite per i seguenti percorsi MoveXY, NewMoveXY, MoveXYZ, PMove e richiede GetPathArray/GetPathArray3D.

## Parametri

- `X` — Mondo X della cella esclusa.
- `Y` — Mondo Y della cella esclusa.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

## Comportamento

- La chiave è composta da X/Y, nessuna mappa e Z. Le coordinate devono essere numeri interi compresi tra 0..65535; uscire dall'intervallo provoca un errore di script.
- I divieti si applicano al runtime dello script chiamante. La nuova rotta o richiesta ne riceve uno snapshot. Un percorso già in esecuzione salva la sua istantanea, incluso il ricalcolo interno. Dopo aver modificato l'elenco, iniziare un nuovo percorso.
- Questa non è una modifica alla mappa: il normale movimento manuale e altri percorsi di runtime non ricevono questo divieto. Puoi lasciare la casella originale, anche se è contrassegnata come vietata.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Escludi la cella vicina dal calcolo - script diretto

**Parametri e flusso di esecuzione:**

- X/Y: cella a est del personaggio.
- Se è possibile un attraversamento, viene restituito un altro percorso completo; il personaggio non si muove.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Aggiungi due celle: funzione script

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge una coppia X/Y.
- La ripetizione di una coppia non crea un secondo divieto separato; Z non è un parametro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3. Posiziona un ostacolo noto in una cella adiacente - classe scenario

**Parametri e flusso di esecuzione:**

- Sostituisci le coordinate con una cella davvero impraticabile. Il comando imposta i dati del percorso locale e non crea un oggetto nel mondo.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
