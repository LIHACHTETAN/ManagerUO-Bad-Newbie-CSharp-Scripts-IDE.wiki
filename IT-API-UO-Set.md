[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Set(object? arg0, object? arg1);
```

Modifica una delle tre impostazioni legacy.

## Parametri

- `name` — Stringa senza distinzione tra maiuscole e minuscole: "finddistance", "grabdelay" o "equipfordress". Il nome sconosciuto viene silenziosamente ignorato.
- `value` - int o double/0x-testo. Per la stringa forma TryStr2Int; il testo errato diventa 0, non un errore.
- `valueStr` - int o double/0x-testo. Per la stringa forma TryStr2Int; il testo errato diventa 0, non un errore.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esiste un setter universale per proprietà arbitrarie.
- Il valore della stringa viene prima convertito TryStr2Int con fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Set stesso non cerca oggetti e non cambia vestiti.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Modifica una delle tre impostazioni legacy.

```csharp
UO.Set("finddistance", 10);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esiste un setter universale per proprietà arbitrarie.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il valore della stringa viene prima convertito TryStr2Int con fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Set stesso non cerca oggetti e non cambia vestiti.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
