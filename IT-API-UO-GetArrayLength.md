[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

Conta le celle immediate dell'array per un'iterazione limitata e una lettura sicura dell'indice.

## Parametri

## Valore restituito

int >= 0. Un Array vuoto e un valore di altro tipo danno 0: il risultato da solo non può verificarne il tipo. Questa è una quantità, non un bool e non l'ultimo indice.

## Comportamento

- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.
- Controlla il tipo di valore e legge Array.Length senza attraversare o sommare. la dichiarazione dei valori della variabile (2) crea tre celle, indici 0..2, comprese quelle vuote.
- Gli elementi nidificati non vengono conteggiati in modo ricorsivo. Per una stringa c'è Len, per Lista/Dizionario c'è il loro Count. UO.GetArrayLength è un nome compatibile per lo stesso assegno locale.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Aggiungi quantità da un elenco limitato - script diretto

**Parametri e flusso di esecuzione:**

- la dichiarazione degli importi variabili (2) crea tre voci. Il ciclo ripete gli indici 0..2 e restituisce 150. Le quantità vengono aggiunte dal ciclo, non da ArrayLength.
- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. Contare separatamente punti e campi di coordinate - funzione script

**Parametri e flusso di esecuzione:**

- Ci sono due punti dell'array nel percorso, ciascuno con tre celle di coordinate. Il risultato è 2|3, non sei. Il personaggio non si muove.
- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. Controlla Primo indice - Classe script

**Parametri e flusso di esecuzione:**

- La linea dà 0; Main non restituisce alcun percorso prima di accedere all'indice. Il controllo è adatto anche per un Array vuoto, ma non fa distinzione tra questi casi.
- Controllo locale: non invia una richiesta al server, non sposta elementi né modifica l'array. Gli esempi contengono dati di addestramento, non inventario in tempo reale.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
