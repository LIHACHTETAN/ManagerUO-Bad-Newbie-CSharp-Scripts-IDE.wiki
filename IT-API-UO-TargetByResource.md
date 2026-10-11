[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

## Parametri

- `ObjID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `Resource` — Elemento grafico/type da cercare, ResolveType consentito; questo non è il numero del campo risorsa di Pascal API.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un elemento. Se trovato != 0, primo bridge.WaitTargetObject(ObjID), poi bridge.UseObject(trovato).
- Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto destinazione-risorsa separato; scope=0 seleziona gli oggetti con RootContainer=Player.Serial, inclusi i contenuti/equipaggiamenti dell'inventario; recursive=true viene passato al bridge, ma questo ramo scope0 stesso utilizza RootContainer.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un elemento. Se trovato != 0, primo bridge.WaitTargetObject(ObjID), poi bridge.UseObject(trovato).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto destinazione-risorsa separato; scope=0 seleziona gli oggetti con RootContainer=Player.Serial, inclusi i contenuti/equipaggiamenti dell'inventario; recursive=true viene passato al bridge, ma questo ramo scope0 stesso utilizza RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
