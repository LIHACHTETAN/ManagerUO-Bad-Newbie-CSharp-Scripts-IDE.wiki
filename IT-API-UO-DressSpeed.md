[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Legge o imposta la pausa tra le operazioni di vestizione/svestizione nel runtime corrente. Aiuta a evitare di inviare una serie di azioni troppo rapidamente per le regole del server.

## Parametri

- `value` - Millisecondi opzionali. Senza discussione: lettura; con argomento il valore è limitato a 10..10000. Il valore iniziale del runtime può essere 0 se il ritardo non è stato ancora specificato; Non puoi scrivere 0 usando questo comando.

## Valore restituito

Nessun argomento: int, millisecondi attuali. Con argomento: null, non esiste alcun valore restituito; quindi leggere UO.DressSpeed() separatamente. Questo non è bool.

## Comportamento

- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- [UO.EquipItems](IT-API-UO-EquipItems) · [UO.UnequipItems](IT-API-UO-UnequipItems) · [UO.DressSpeed](IT-API-UO-DressSpeed) · [UO.DropDelay](IT-API-UO-DropDelay) · [UO.ObjAtLayerEx](IT-API-UO-ObjAtLayerEx)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. DressSpeed - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Leggere la pausa corrente e selezionare il minimo per la serie successiva; 0 indica un ritardo che non è stato ancora specificato.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Impostare 350 ms e controllare separatamente il valore memorizzato. Non è possibile assegnare il risultato di un setter a una variabile: setter restituisce Unit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ConfigureDressDelay accetta l'impostazione dello script. 15000 è limitato a 10000 ms; L'assistente restituisce i millisecondi effettivamente salvati.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
