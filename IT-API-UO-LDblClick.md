[Українська](API-UO-LDblClick) · [Русский](RU-API-UO-LDblClick) · [English](EN-API-UO-LDblClick) · [Deutsch](DE-API-UO-LDblClick) · [Français](FR-API-UO-LDblClick) · [Italiano](IT-API-UO-LDblClick) · [Español](ES-API-UO-LDblClick) · [繁體中文](ZH-TW-API-UO-LDblClick) · [日本語](JA-API-UO-LDblClick) · [한국어](KO-API-UO-LDblClick)

# UO.LDblClick

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.LDblClick(object? arg0, object? arg1);
```

Sintetizza un doppio clic del mouse: pulsante sinistro.

## Parametri

- `x` - int X nei pixel della finestra ClassicUO, non nelle coordinate globali.
- `y` - int Y nei pixel della finestra ClassicUO, non nelle coordinate globali.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Il bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton giù/su due volte. Non c'è pausa tra i doppi clic.
- Richiede una finestra grafica ClassicUO aperta con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Sintetizza un doppio clic del mouse: pulsante sinistro.

```csharp
UO.LDblClick(100, 100);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Il bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton giù/su due volte. Non c'è pausa tra i doppi clic.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Richiede una finestra grafica ClassicUO aperta con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```
