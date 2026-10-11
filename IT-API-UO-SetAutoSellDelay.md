[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

Imposta il ritardo della vendita automatica e salva il profilo corrente.

## Parametri

- `Value` — Numero richiesto di millisecondi. Un valore negativo è limitato a 0, un valore maggiore di 65535 è limitato al numero 65535. 0 disabilita il ritardo aggiuntivo, ma non disabilita il trading automatico stesso.

## Valore restituito

void: nessun valore restituito. Chiama come una linea separata, quindi usa GetAutoSellDelay() per leggere l'impostazione effettiva. Se non è presente alcun profilo, il setter non salva nulla; getter in questo stato fornisce lo standard 3 ms.

## Comportamento

- L'impostazione è generale per il profilo corrente: le modifiche in un altro script o UI saranno visibili la prossima volta che lo leggerai. Zero è un'impostazione valida, non un segno di dati mancanti e non un motivo per ripristinare la vecchia cache degli script.
- Il valore predefinito è 3 ms. Dopo aver inviato un'operazione automatica, il gestore imposta l'ora per la successiva operazione consentita. Gli elenchi fornitori arrivati ​​prima non vengono elaborati da questo passaggio; getter non attiva un'attesa e non invia un acquisto/vendita.
- Questo non è un ritardo di MassMove, Drag/Drop o trading manuale. Il nuovo valore viene applicato quando si pianifica il ritardo successivo; il momento già assegnato non viene ricalcolato.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Imposta l'intervallo 350 ms - script diretto

**Parametri e flusso di esecuzione:**

- Valore=350 — millisecondi tra le operazioni automatiche consentite.
- L'impostazione viene salvata nel profilo corrente ed è visibile ad altri script.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2. Rimuovere ulteriore ritardo - funzione script

**Parametri e flusso di esecuzione:**

- Valore=0 ha un significato indipendente; non viene sostituito dal precedente valore diverso da zero.
- Cambia solo il ritardo. Le regole, gli elenchi e il cambio automatico generale del trading vengono impostati separatamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Applica valore calcolato - Classe script

**Parametri e flusso di esecuzione:**

- richiesto=70000 supera il massimo. applicato legge il profilo dopo le restrizioni del setter.
- Quando il profilo viene caricato, il risultato sarà 65535. Per ripristinare il ritardo standard, chiama esplicitamente il setter con 3.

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
