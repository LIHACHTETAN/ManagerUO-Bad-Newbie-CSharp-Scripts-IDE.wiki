[Українська](API-UO-Equipt-Integer) · [Русский](RU-API-UO-Equipt-Integer) · [English](EN-API-UO-Equipt-Integer) · [Deutsch](DE-API-UO-Equipt-Integer) · [Français](FR-API-UO-Equipt-Integer) · [Italiano](IT-API-UO-Equipt-Integer) · [Español](ES-API-UO-Equipt-Integer) · [繁體中文](ZH-TW-API-UO-Equipt-Integer) · [日本語](JA-API-UO-Equipt-Integer) · [한국어](KO-API-UO-Equipt-Integer)

# UO.Equipt

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Equipt(object? arg0, object? arg1);
```

## Parametri

- `arg0` / layer - numero intero del livello dell'apparecchiatura. Mano destra - 1, sinistra - 2. Scegli uno slot per oggetti reali.
- `arg1` / type - un intero graphic di un oggetto, ad esempio 0x0F51 per un pugnale. Questo non è serial. Cerca qualsiasi hue nel contenuto caricato dello zaino e nei contenitori nidificati.

## Valore restituito

Questo modulo C# restituisce int: 1 se il cliente ha accettato la richiesta di outfit, 0 altrimenti. Passa due numeri interi (numero del livello e graphic); i valori stringa selezionano un contratto runtime diverso e non sono adatti a questo modulo. La chiamata non attende la conferma del server. Per il nome di un livello di stringa, utilizzare [UO.EquipT](IT-API-UO-EquipT), che restituisce void.

## Comportamento

- Entrambi gli argomenti sono obbligatori. Prima FindType cerca un oggetto nello zaino, poi Equip ne verifica l'idoneità. La ricerca aggiorna i risultati complessivi FindItem/FindCount/GetFoundItems. Se ci sono più corrispondenze viene selezionato il primo elemento idoneo alla ricerca; Non esiste una scelta separata per qualità, hue o nome.
- Il cliente controlla la bandiera indossabile, lo strato effettivo dell'oggetto (1..29) e la capacità di sollevarlo. L'articolo deve essere caricato. Il server decide inoltre se è consentito indossarlo; una richiesta locale accettata non dimostra il successo.
- Se manca un articolo, il modulo null visualizza il messaggio Nessun articolo trovato; la forma numerica restituisce 0. Se devi selezionare un elemento specifico per colore/serial, utilizza FindType e Equip separati. [UO.Equip](IT-API-UO-Equip) prende ID dell'oggetto trovato.
- Durante l'attesa di una risposta, non avviare contemporaneamente il trasferimento di un altro articolo. Controlla le modifiche al livello anziché ripetere l'azione all'infinito.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Richiedi l'equipaggiamento del pugnale tramite graphic - script diretto

**Parametri e flusso di esecuzione:**

- Entrambi gli argomenti sono numeri interi: strato 1 e graphic del pugnale. Il valore 1 conferma che la richiesta è stata accettata dal client anziché dal server.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

### 2. Controlla lo slot dopo la richiesta - funzione script

**Parametri e flusso di esecuzione:**

- L'attesa non sostituisce il controllo: viene letto ciò che è effettivamente presente sul livello. Lo script non ripete il trasferimento all'infinito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

### 3. Indossalo solo quando l'articolo richiesto non è disponibile - classe scenario

**Parametri e flusso di esecuzione:**

- Innanzitutto viene controllata l'attrezzatura attuale; Dopo una richiesta, la verifica è limitata a venti tentativi.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```
