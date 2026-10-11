[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClearBadObjectList();
```

Rimuove tutte le regole type/hue/radius aggiunte da SetBadObject nel runtime corrente.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non è true/false o il numero di passi.

## Comportamento

- Non ci sono parametri. Chiamare di nuovo quando la lista è vuota è sicuro.
- Non pulisce SetBadLocation né rimuove le ostruzioni naturali. Una nuova richiesta di movimento o percorso utilizza l'elenco deselezionato; il percorso precedentemente avviato salva la propria istantanea.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Reimposta regole elemento - Script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; la chiamata viene registrata su una linea separata.
- Non c'è nessun risultato true/false e non c'è nessun numero di regole cancellate.

```csharp
UO.ClearBadObjectList();
```

### 2. Sostituisci set di regole - Funzione script

**Parametri e flusso di esecuzione:**

- Dopo la cancellazione, viene aggiunto solo type=0x398C di qualsiasi colore.
- Raggio=2 esclude un quadrato 5×5 attorno agli elementi adatti nel percorso successivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. Ricalcola il percorso dopo il ripristino completo dei divieti dell'applicazione - classe script

**Parametri e flusso di esecuzione:**

- Le due liste sono indipendenti: entrambi i comandi vengono chiamati per resettarle entrambe.
- I tre quadrati a est sono un esempio di bersaglio. La transitabilità della mappa, l'altitudine e il limite di ricerca vengono preservati; un array vuoto è ancora un risultato valido.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
