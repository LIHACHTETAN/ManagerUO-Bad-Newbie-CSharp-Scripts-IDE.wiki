[Українська](API-UO-Sound) · [Русский](RU-API-UO-Sound) · [English](EN-API-UO-Sound) · [Deutsch](DE-API-UO-Sound) · [Français](FR-API-UO-Sound) · [Italiano](IT-API-UO-Sound) · [Español](ES-API-UO-Sound) · [繁體中文](ZH-TW-API-UO-Sound) · [日本語](JA-API-UO-Sound) · [한국어](KO-API-UO-Sound)

# UO.Sound

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Sound(object? arg0);
```

Riproduce l'audio su ID dalle risorse client.

## Parametri

- `soundId` - int ID risorsa suono UO; non il percorso verso WAV e non la durata.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(suono) viene eseguito nel thread del gioco.
- Richiede una finestra grafica aperta con audio. Un errore mancante GUI potrebbe terminare la chiamata; Questo comando void non restituisce un risultato di riproduzione. Per un file locale, utilizzare PlayWav.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Riproduce l'audio su ID dalle risorse client.

```csharp
UO.Sound(0x0040);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(suono) viene eseguito nel thread del gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Richiede una finestra grafica aperta con audio. Un errore mancante GUI potrebbe terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale, utilizzare PlayWav.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```
