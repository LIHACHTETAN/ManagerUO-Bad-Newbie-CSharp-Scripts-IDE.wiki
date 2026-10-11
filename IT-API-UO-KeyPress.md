[Українська](API-UO-KeyPress) · [Русский](RU-API-UO-KeyPress) · [English](EN-API-UO-KeyPress) · [Deutsch](DE-API-UO-KeyPress) · [Français](FR-API-UO-KeyPress) · [Italiano](IT-API-UO-KeyPress) · [Español](ES-API-UO-KeyPress) · [繁體中文](ZH-TW-API-UO-KeyPress) · [日本語](JA-API-UO-KeyPress) · [한국어](KO-API-UO-KeyPress)

# UO.KeyPress

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.KeyPress(object? arg0);
void UO.KeyPress(object? arg0, object? arg1);
void UO.KeyPress(object? arg0, object? arg1, object? arg2);
```

Sintetizza una o più pressioni di tasti virtuali.

## Parametri

- `key` - int chiave virtuale Windows, convertito in byte. Non è una stringa di caratteri, né è un target ID.
- `count` — Numero opzionale di ripetizioni, predefinito 1. 0/negativo - nessuna pressione o attesa.
- `delay` - Pausa opzionale di millisecondi dopo ogni pressione, inclusa l'ultima; l'impostazione predefinita è 105. Trasmesso tramite bridge.Wait senza ulteriori restrizioni da parte di questa funzione.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Press inoltra tutti i moduli a KeyPress. KeyPress esegue un conteggio del loop>0: bridge.KeyPress(tasto), bridge.Wait(ritardo), conteggio--. Bridge invia user32 keybd_event giù/su.
- Richiede Graphics ClassicUO aperta con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Sintetizza una o più pressioni di tasti virtuali.

```csharp
UO.KeyPress(0x70);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Press inoltra tutti i moduli a KeyPress. KeyPress esegue un conteggio del loop>0: bridge.KeyPress(tasto), bridge.Wait(ritardo), conteggio--. Bridge invia user32 keybd_event giù/su.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Richiede Graphics ClassicUO aperta con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```
