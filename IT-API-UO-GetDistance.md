[Українська](API-UO-GetDistance) · [Русский](RU-API-UO-GetDistance) · [English](EN-API-UO-GetDistance) · [Deutsch](DE-API-UO-GetDistance) · [Français](FR-API-UO-GetDistance) · [Italiano](IT-API-UO-GetDistance) · [Español](ES-API-UO-GetDistance) · [繁體中文](ZH-TW-API-UO-GetDistance) · [日本語](JA-API-UO-GetDistance) · [한국어](KO-API-UO-GetDistance)

# UO.GetDistance

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Misura la distanza nelle celle in base alle differenze X/Y massime. Questa è una stima geometrica senza pathfinding.

## Parametri

- `id` — Un argomento: serial o l'alias dell'oggetto caricato, la distanza alla quale vuoi arrivare.
- `ObjID` — Un argomento: serial o l'alias dell'oggetto caricato, la distanza alla quale vuoi arrivare.
- `x` — Due argomenti: destinazione mondiale. L'inizio è GetX(self), GetY(self).
- `y` — Due argomenti: destinazione mondiale. L'inizio è GetX(self), GetY(self).
- `id1` - Nella forma a tre argomenti - serial/alias dell'oggetto le cui coordinate fungono da origine.
- `x1` — Nella forma a quattro argomenti, le coordinate dell'origine. Nessun oggetto è necessario per questo modulo.
- `y1` — Nella forma a quattro argomenti, le coordinate dell'origine. Nessun oggetto è necessario per questo modulo.
- `x2` — Nei moduli con tre/quattro argomenti, le coordinate finali. Non confonderli con serial del secondo oggetto.
- `y2` — Nei moduli con tre/quattro argomenti, le coordinate finali. Non confonderli con serial del secondo oggetto.

## Valore restituito

int - max(abs(x2-x1), abs(y2-y1)): orizzontale, verticale e diagonale rispetto a una cella adiacente hanno una distanza 1. L'altezza Z e gli ostacoli non vengono presi in considerazione. Per l'incognita serial, la forma ad un argomento restituisce 0; per un oggetto esistente in assenza di un carattere - 65535. Per id1 sconosciuto, la forma a tre argomenti utilizza (0,0), quindi controlla prima Exists(id1).

## Comportamento

- La forma a oggetto singolo utilizza l'attuale centro del raggio World.RangeSize e l'ultima posizione nella coda dei passi del mob in movimento. Durante il movimento, il risultato può differire dal calcolo tramite GetX/GetY.
- I moduli delle coordinate funzionano con i numeri passati. Per le coordinate del gioco, utilizzare l'intervallo 0..65535; i valori int estremi e l'overflow della differenza non sono coordinate supportate.
- La squadra non promette che l'obiettivo sarà raggiungibile. Per muoverti, hai bisogno di MoveXY/NewMoveXY e controllarne il risultato; i muri possono allungare il percorso vero e proprio.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla l'intervallo fino al target: script diretto

**Parametri e flusso di esecuzione:**

- l'obiettivo è serial, non type. Il controllo Exists impedisce che lo zero di un oggetto sconosciuto venga scambiato per un bersaglio vicino.
- distance<=2 controlla la distanza X/Y. Visibilità e passabilità vengono controllate separatamente.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Distanza tra due punti - funzione dello script

**Parametri e flusso di esecuzione:**

- x1=100, y1=200, x2=103, y2=204. Le differenze sono 3 e 4.
- Il risultato è 4, non 7 e non l'euclideo 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

### 3. Inizia da un oggetto e dal tuo personaggio - classe script

**Parametri e flusso di esecuzione:**

- I due argomenti x/y utilizzano la posizione corrente di self. I tre argomenti id1/x2/y2 consentono di specificare esplicitamente l'oggetto iniziale.
- A una posizione costante, entrambe le quantità sono uguali a 3. Le coordinate devono rimanere entro i confini della mappa.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```
