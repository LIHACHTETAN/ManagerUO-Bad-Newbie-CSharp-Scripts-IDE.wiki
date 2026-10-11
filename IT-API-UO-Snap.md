[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

Salva un'istantanea della finestra grafica del client.

## Parametri

- `name` - Nome file opzionale. .jpg/.jpeg seleziona JPEG, altro/nessuno seleziona PNG. Le directory dal nome vengono rimosse; Viene utilizzato solo il nome di base.
- `file` - Nome file opzionale. .jpg/.jpeg seleziona JPEG, altro/nessuno seleziona PNG. Le directory dal nome vengono rimosse; Viene utilizzato solo il nome di base.
- `quality` - Opzionale int, predefinito 100, limitato a 1..100. Colpisce JPEG; PNG non utilizza la qualità con perdita.
- `includeUI` - Opzionale bool, predefinito true. false disegna il mondo/l'illuminazione senza UI.

## Valore restituito

Flag numerico int: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza una finestra grafica, RequireGameView genera un errore prima di TakeScreenshot.

## Comportamento

- TakeScreenshot scrive in ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente il nome in base alla data se vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.
- Con UI legge il backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva un'istantanea della finestra grafica del client.

```csharp
UO.Print(UO.Snap());
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- TakeScreenshot scrive in ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente il nome in base alla data se vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Con UI legge il backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
