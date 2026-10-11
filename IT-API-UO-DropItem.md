[Українська](API-UO-DropItem) · [Русский](RU-API-UO-DropItem) · [English](EN-API-UO-DropItem) · [Deutsch](DE-API-UO-DropItem) · [Français](FR-API-UO-DropItem) · [Italiano](IT-API-UO-DropItem) · [Español](ES-API-UO-DropItem) · [繁體中文](ZH-TW-API-UO-DropItem) · [日本語](JA-API-UO-DropItem) · [한국어](KO-API-UO-DropItem)

# UO.DropItem

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.DropItem(object? arg0, object? arg1, object? arg2, object? arg3);
```

Reimposta un elemento precedentemente raccolto con successo tramite Drag/DragItem nello stesso runtime.

## Parametri

- `MoveIntoID` — Destinazione seriale, backpack o imposta il nome AddObject. Il numero 0 significa terra. Usa backpack anziché self: questo argomento di basso livello risolve self in serial di un personaggio.
- `X` — Per un contenitore — posizionalo all'interno del gump (-1/65535 automaticamente); per la terra - mondo X.
- `Y` — Per un contenitore — posizionalo all'interno del gump (-1/65535 automaticamente); per la terra - mondo Y.
- `Z` — Ripristina altezza; nel contenitore solitamente 0, a terra il punto Z effettivo.

## Valore restituito

int 1 - il reset è stato inviato e il cursore è contrassegnato Dropped; 0 - Non è andato a buon fine DragItem, il cursore è cambiato/non accessibile o l'assegnazione non è valida. Metadati object? la compatibilità non modifica questo risultato. Non è una quantità o serial.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Tutti e quattro gli argomenti sono obbligatori. Questa opzione non riprende l'oggetto; Drop e MoveItem eseguono un riporto completo serial.
- Viene verificato che ad essere trattenuto sia l'elemento memorizzato da questo runtime. Un oggetto preso da qualcun altro o preso con le mani non deve cadere accidentalmente.
- Dopo l'invio, la memoria di acquisizione viene cancellata. L'impostazione GrabDelay aggiunge una pausa al flusso dello script. Il guasto del server è possibile dopo la restituzione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Spazio automatico nello zaino - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- L'acquisizione riuscita viene verificata prima del rilascio.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Spazio all'interno del torace - funzione dello script

**Parametri e flusso di esecuzione:**

- il petto è specificato tramite AddObject. X=60/Y=70 — coordinate nel suo gump.
- importo=10 si riferisce a Drag, DropItem non ha una propria quantità.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Posizionalo a terra sotto la classe personaggio - scenario

**Parametri e flusso di esecuzione:**

- MoveIntoID=0 seleziona chiaramente il terreno.
- X/Y/Z è il punto del mondo, non le coordinate del contenitore.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
