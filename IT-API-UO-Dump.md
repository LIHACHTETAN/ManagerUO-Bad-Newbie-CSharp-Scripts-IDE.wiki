[Українська](API-UO-Dump) · [Русский](RU-API-UO-Dump) · [English](EN-API-UO-Dump) · [Deutsch](DE-API-UO-Dump) · [Français](FR-API-UO-Dump) · [Italiano](IT-API-UO-Dump) · [Español](ES-API-UO-Dump) · [繁體中文](ZH-TW-API-UO-Dump) · [日本語](JA-API-UO-Dump) · [한국어](KO-API-UO-Dump)

# UO.Dump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Stampa un'istantanea diagnostica di un oggetto noto al client.

## Parametri

- `object` - Opzionale serial/link. Senza argomenti, viene utilizzato bridge.LastTarget.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Il messaggio contiene serial come 0xXXXXXXX, nome, graphic/type, hue e X/Y/Z. I campi vengono letti dal modello locale; un oggetto mancante fornisce un nome vuoto e campi nulli. Il comando non richiede le proprietà del server più recenti.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Istantanea dell'ultimo obiettivo: script diretto

**Parametri e flusso di esecuzione:**

- Un argomento mancante significa LastTarget.

```csharp
UO.Dump();
```

### 2. Autoscatto: funzione script

**Parametri e flusso di esecuzione:**

- Tutti i campi sono specifici per il tuo personaggio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

### 3. Istantanea dell'oggetto ispezionato - Classe script

**Parametri e flusso di esecuzione:**

- Il test Exists separa un modello mancante da un oggetto con zero campi.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
