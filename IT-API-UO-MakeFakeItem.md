[Українська](API-UO-MakeFakeItem) · [Русский](RU-API-UO-MakeFakeItem) · [English](EN-API-UO-MakeFakeItem) · [Deutsch](DE-API-UO-MakeFakeItem) · [Français](FR-API-UO-MakeFakeItem) · [Italiano](IT-API-UO-MakeFakeItem) · [Español](ES-API-UO-MakeFakeItem) · [繁體中文](ZH-TW-API-UO-MakeFakeItem) · [日本語](JA-API-UO-MakeFakeItem) · [한국어](KO-API-UO-MakeFakeItem)

# UO.MakeFakeItem

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.MakeFakeItem(object? arg0);
void UO.MakeFakeItem(object? arg0, object? arg1);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MakeFakeItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Crea o modifica solo un elemento client locale.

## Parametri

- `type` - Obbligatorio graphic 1..65535; senza nome da type a ResolveType: questo ramo legacy utilizza Arg/int.
- `serial` - Elemento serial opzionale. 0 (default) assegna un ID libero dall'intervallo locale attorno a 0x7FFEFFFF; un elemento esplicito serial può corrispondere a un elemento già caricato e modificarne il modello locale.
- `count` - Quantità opzionale, predefinita 1. Il non positivo diventa 1; massimo 65535.
- `color` - Opzionale hue, predefinito 0; limitato a 0..65535.
- `x` - Coordinate mondiali opzionali, per impostazione predefinita sono self; quelli negativi usano self, quindi si limitano a 0..65535. Z è sempre il Player.Z corrente.
- `y` - Coordinate mondiali opzionali, per impostazione predefinita sono self; quelli negativi usano self, quindi si limitano a 0..65535. Z è sempre il Player.Z corrente.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- CreateFakeItem richiede Giocatore e graphic/oggetto serial valido. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground contenitore 0xFFFFFFFF, graphic/importo/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.
- Il comando Legacy scarta il serial restituito. Quando 0 visualizza un messaggio di errore. Il server non crea l'oggetto: l'azione non fornisce un oggetto reale, un bottino o diritti di trasferimento. Ad esempio, lascia serial=0.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Crea o modifica solo un elemento client locale.

```csharp
UO.MakeFakeItem(0x0E21);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- CreateFakeItem richiede Giocatore e graphic/oggetto serial valido. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground contenitore 0xFFFFFFFF, graphic/importo/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il comando Legacy scarta il serial restituito. Quando 0 visualizza un messaggio di errore. Il server non crea l'oggetto: l'azione non fornisce un oggetto reale, un bottino o diritti di trasferimento. Ad esempio, lascia serial=0.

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
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```
