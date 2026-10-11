[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Richiede la direzione e la velocità della barca.

## Parametri

- `Direction` - int, bit bassi 3 specificano la direzione 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, limitato a 0..255 e ridotto a byte; 0—richiesta di arresto. Codice del protocollo, non velocità in celle/secondo.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direzione&7), clamp(velocità,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.
- Non sposta il personaggio attraverso Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la direzione e la velocità della barca.

```csharp
UO.MoveBoat(0, 1);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direzione&7), clamp(velocità,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non sposta il personaggio attraverso Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
