[Українська](API-UO-moveCheckStamina) · [Русский](RU-API-UO-moveCheckStamina) · [English](EN-API-UO-moveCheckStamina) · [Deutsch](DE-API-UO-moveCheckStamina) · [Français](FR-API-UO-moveCheckStamina) · [Italiano](IT-API-UO-moveCheckStamina) · [Español](ES-API-UO-moveCheckStamina) · [繁體中文](ZH-TW-API-UO-moveCheckStamina) · [日本語](JA-API-UO-moveCheckStamina) · [한국어](KO-API-UO-moveCheckStamina)

# UO.moveCheckStamina

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? arg0);
```

Resistenza minima per i comandi di movimento.

## Parametri

- `value` - Nuovo valore facoltativo. Intero >=0; il negativo diventa 0. Lo zero disattiva il controllo della soglia.

## Valore restituito

int è il valore attualmente memorizzato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.

## Comportamento

- L'impostazione viene memorizzata nello stato di runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.
- La restituzione del valore originale viene mostrata per il completamento normale. Dopo un arresto anomalo, le seguenti righe di ripristino non vengono eseguite.
- L'impostazione predefinita è 1. Il valore 0 disabilita questo controllo locale; positivo imposta la resistenza minima. Al di sotto della soglia, il lancio viene rifiutato o il movimento viene interrotto anziché attendere il ripristino della resistenza.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Impostazioni di lettura: script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti, lo stato non cambia.
- valore è il valore numerico di questa impostazione.

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

### 2. Imposta valore esplicito - Funzione script

**Parametri e flusso di esecuzione:**

- valore=15. Intero >=0; il negativo diventa 0. Lo zero disattiva il controllo della soglia.
- applicato mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveCheckStamina(15);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. Applicare a una sezione dello script - classe script

**Parametri e flusso di esecuzione:**

- precedente memorizza l'impostazione iniziale; NewMoveXY è limitato a 3000 ms.
- L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
