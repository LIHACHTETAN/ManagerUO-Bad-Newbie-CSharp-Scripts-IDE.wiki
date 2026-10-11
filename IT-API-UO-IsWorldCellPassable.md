[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Controlla una transizione verso una cella del mondo adiacente e restituisce la bandiera passabile insieme all'altezza.

## Parametri

- `CurrX` — Coordinata X obbligatoria del mondo della cella sorgente. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `CurrY` — Coordinata Y obbligatoria del mondo della cella sorgente. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `CurrZ` - Altezza iniziale obbligatoria −128..127. Questa è l'altezza del mondo, non il numero del piano. L'altezza non valida viene rifiutata e non tagliata.
- `DestX` — Coordinata X obbligatoria del mondo della cella bersaglio. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `DestY` — Coordinata Y obbligatoria del mondo della cella bersaglio. Intero 0..65535 all'interno della mappa caricata; questa non è una coordinata gump.
- `DestZ` - Ingresso obbligatorio Z di riserva, solitamente CurrZ. Questa non è una var: la variabile non cambia e non imposta il floor richiesto. Leggi l'altezza calcolata dal risultato [1]. Questo ponte restituisce sempre la sua altezza; l'argomento è necessario per la compatibilità con la forma Pascal.
- `WorldNum` — Numero della carta obbligatoria: UO.WorldNum(). Viene controllata solo la mappa corrente con dimensioni note; L'altra mappa non verrà caricata.

## Valore restituito

Matrice di due int: [0] - passabilità, 1 (condizione soddisfatta), 0 (condizione non soddisfatta); [1] - calcolato Z. Solo il primo elemento è logico. L'array stesso non può essere paragonato a true. L'altezza 0/negativo è accettabile; per [0]=0 l'altezza non dimostra la raggiungibilità. Il rifiuto degli argomenti restituisce [0, CurrZ].

## Comportamento

- Nessun movimento, apertura di porte, mirino o pacchetti di rete. Viene letta la geometria locale esistente; il server potrebbe successivamente rifiutare il passaggio. Due richieste possono vedere stati diversi.
- La cella adiacente è accettata (la differenza X/Y non è superiore a 1). Bersaglio più distante, uscita dalla mappa, assenza di un personaggio/carta e IsDestroyed dare un rifiuto prima del calcolo. Per un percorso completo, utilizzare GetPathArray o NewMoveXY.
- Lo stesso X/Y valido fornisce [1, CurrZ] senza controllo delle collisioni: nessun passaggio necessario. Questa non è una prova della capacità di fuggire dalla gabbia. Le condizioni del personaggio e le attuali regole di Pathfinder influenzano il passo adiacente; senza geometria caricata potrebbe essere rifiutato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controlla la cella a est: scrittura diretta

**Parametri e flusso di esecuzione:**

- x/y/z è la posizione iniziale, x+1/y è la cella adiacente, il sesto parametro z è la Z di riserva, l'ultimo è la carta corrente. result[0] viene controllato prima di utilizzare result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Leggi Z senza modificare l'argomento di input - funzione script

**Parametri e flusso di esecuzione:**

- proposedZ rimane 0 dopo la chiamata. targetZ è preso dal risultato[1], non dall'argomento. In caso di fallimento, l'esempio non fa inferenze sull'altezza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione completa IsCellOpen - classe di script

**Parametri e flusso di esecuzione:**

- L'helper completo sotto Main accetta sorgente X/Y/Z, destinazione X/Y e mappa. Aggiunge il sesto argomento richiesto e restituisce solo int 1/0, non un array. Pertanto, il risultato di IsCellOpen può essere confrontato con true. Il codice non sposta il carattere.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
