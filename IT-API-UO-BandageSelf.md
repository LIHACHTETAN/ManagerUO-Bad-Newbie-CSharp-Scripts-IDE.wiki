[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.BandageSelf();
```

Posiziona il personaggio come bersaglio UO.Wait e usa una benda di tipo `0x0E21` selezionata dallo zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.

## Parametri

Non ci sono parametri.

## Valore restituito

`void`. Il metodo non restituisce lo stato del trattamento e non attende il completamento del bendaggio.

## Comportamento

- Runtime imposta l'obiettivo `Self`, quindi cerca nello zaino l'oggetto di tipo `0x0E21` più simile a qualsiasi hue e lo utilizza. Se la benda non viene trovata, la ricerca segnala l'accaduto al log di sistema; il risultato della ricerca non viene restituito allo script chiamante. La possibilità e il risultato del trattamento dipendono dallo stato del server del personaggio.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Usa la benda trovata nello zaino su te stesso una volta. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Usa la benda trovata nello zaino su te stesso una volta.

```csharp
UO.BandageSelf();
```

### 2. Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del trattamento. - funzione di script

**Parametri e flusso di esecuzione:**

- Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del trattamento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
