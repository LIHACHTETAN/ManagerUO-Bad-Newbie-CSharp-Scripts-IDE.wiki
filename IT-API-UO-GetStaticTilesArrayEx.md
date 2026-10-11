[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Cerca voci statiche/multiple/item tramite graphic/type in un rettangolo.

## Parametri

- `Xmin` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `Ymin` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `Xmax` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `Ymax` - Coordinate mondiali di due angoli, inclusi; 0..65535. Gli angoli riorganizzati sono normalizzati. Area non superiore a 1 000 000 celle; i confini non validi causano un errore di script prima che la mappa venga letta.
- `WorldNum` — Mappa/sfaccettatura 0..255; utilizzare UO.WorldNum(). Un'altra mappa fornisce un Array vuoto. Se la mappa cambia tra i blocchi, il risultato parziale viene scartato.
- `TileTypes` — Array di numerici graphic/type; ogni type corrispondente è acceso. La ripetizione di type non duplica le voci. Anche lo scalare viene preso come uno type. Array vuoto significa tutto type; un array di uno 0 cerca solo 0.

## Valore restituito

Voci dell'array [graphic, X, Y, Z, hue]; tutti i campi int. graphic - type, Z - base, hue - colore. Più voci di cella rimangono separate. Nessuna corrispondenza: array vuoto. La quantità è ArrayLength(risultato), non il risultato stesso. Gli indici iniziano con 0. Questo non è un record bool, serial o Pascal; non esiste un settimo parametro di output.

## Comportamento

- Vengono letti i dati locali. La ricerca non cambia FindItem/FindCount e non esegue un comando di spostamento, bersaglio o di rete.
- Ordine: X ascendente, all'interno di X - Y ascendente. Le registrazioni di una cella preservano l'ordine del bridge; non è ordinato per distanza o altezza.
- La ricerca viene elaborata in blocchi fino a 32 celle con un budget flessibile di circa 1 ms. L'annullamento viene controllato tra una porzione e l'altra. Una cella complessa o una lettura a freddo potrebbero superare il budget. È meglio dividere una vasta area; il mondo può cambiare durante la lettura.
- Il ramo Statico del cliente corrente comprende Statico, Multi e Articolo dalla cella, compresi gli oggetti caricati a terra; Terreno e Mobile non sono inclusi. È più ampia della classica selezione di soli file statici.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Cerca vicino a un personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- x/y — posizione self, mappa — mappa corrente. La regione 3×3 comprende i confini. Nell'Es vengono trasmessi due type, nella forma normale uno. Modifica i campioni in base alle tue risorse; questo è un oggetto graphic, non un oggetto ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Angoli riorganizzati e output di tutti i campi - funzione script

**Parametri e flusso di esecuzione:**

- La regione 2×2 viene trasferita dall'angolo maggiore a quello minore. L'algoritmo stesso normalizza i confini. riga: un record; PrintTile viene dichiarato nella sua interezza e formatta solo numeri, senza spostare nulla. graphic - type, x/y - coordinate, z - altezza, hue - colore. Per i terreni viene passato il condizionale hue=0: non vi è alcun campo colore nel record dei terreni.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Nuovo sondaggio con limite di tentativi - Classe script

**Parametri e flusso di esecuzione:**

- Non più di tre ricerche per una cella; tra i tentativi WaitAsync(250). Ogni chiamata crea un nuovo risultato. La lunghezza zero significa che non ci sono corrispondenze ora, piuttosto che l'oggetto manca permanentemente dal server.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
