[Українська](API-UO-SetCatchBag) · [Русский](RU-API-UO-SetCatchBag) · [English](EN-API-UO-SetCatchBag) · [Deutsch](DE-API-UO-SetCatchBag) · [Français](FR-API-UO-SetCatchBag) · [Italiano](IT-API-UO-SetCatchBag) · [Español](ES-API-UO-SetCatchBag) · [繁體中文](ZH-TW-API-UO-SetCatchBag) · [日本語](JA-API-UO-SetCatchBag) · [한국어](KO-API-UO-SetCatchBag)

# UO.SetCatchBag

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? arg0);
```

## Parametri

- `container` - Numero seriale del contenitore, nome salvato, "backpack" o "my". 0 annulla l'assegnazione. Senza argomenti, viene utilizzato lastobject: l'ultimo oggetto applicato, non reimpostato. Se il nome non si risolve in positivo serial, l'assegnazione viene rimossa. L'installazione stessa non verifica la disponibilità del server e l'idoneità dell'oggetto per la migrazione.

## Valore restituito

void: nessun valore restituito. Non puoi usare var result = UO.SetCatchBag(...), se UO.SetCatchBag(...), o aspettarti il ​​numero 1 come conferma. Il movimento effettivo viene eseguito da un comando separato, ad esempio Grab.

## Comportamento

- UO.SetCatchBag() e UO.SetReceivingContainer() hanno valori di forma diversi senza argomenti: il primo accetta lastobject, il secondo reimposta il contenitore.
- Reset esplicito: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() o UO.SetCatchBag(0). Dopo il ripristino, Grab utilizza il suo zaino senza un incarico separato.
- L'impostazione serial non significa che il server consentirà il posizionamento dell'elemento lì. Distanza, esistenza e disponibilità vengono verificate durante il trasferimento vero e proprio.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Assegna esplicitamente il tuo zaino - script diretto

**Parametri e flusso di esecuzione:**

- Il parametro del contenitore singolo riceve la stringa "backpack". Il runtime lo consente in serial del tuo zaino.
- La chiamata viene scritta su una riga separata senza risultato var perché restituisce Unit. Il messaggio Print descrive l'impostazione e non conferma il trasferimento dell'articolo.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

### 2. Seleziona l'ultimo contenitore utilizzato - funzione script

**Parametri e flusso di esecuzione:**

- Questo sovraccarico non ha parametri: internamente viene utilizzato il nome lastobject.
- Le parentesi vuote non significano reset. Preselezionare il contenitore appropriato semplicemente facendo doppio clic. La disponibilità delle borse per il trasporto effettivo dipende dallo stato attuale del gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

### 3. Imposta un serial specifico e quindi restituisce la destinazione predefinita: classe di script

**Parametri e flusso di esecuzione:**

- Nella prima chiamata, container=bag contiene la stringa esadecimale serial. 0x40001234 è un esempio, devi sostituirlo con il tuo valore.
- Nella seconda chiamata, container=0 ne annulla l'assegnazione. I successivi Grab senza contenitore esplicito utilizzano uno zaino.
- Il ripristino si trova dopo il blocco di trasporto previsto. L'impostazione e il ripristino non restituiscono un risultato e non spostano gli elementi autonomamente.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```
