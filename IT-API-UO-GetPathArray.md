[Українська](API-UO-GetPathArray) · [Русский](RU-API-UO-GetPathArray) · [English](EN-API-UO-GetPathArray) · [Deutsch](DE-API-UO-GetPathArray) · [Français](FR-API-UO-GetPathArray) · [Italiano](IT-API-UO-GetPathArray) · [Español](ES-API-UO-GetPathArray) · [繁體中文](ZH-TW-API-UO-GetPathArray) · [日本語](JA-API-UO-GetPathArray) · [한국어](KO-API-UO-GetPathArray)

# UO.GetPathArray

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna mossa.

## Parametri

- `Xdst` — Coordinata mondiale X della destinazione, 0..65535. Questo non è serial o una posizione all'interno di un gump.
- `x` — Coordinata mondiale X della destinazione, 0..65535. Questo non è serial o una posizione all'interno di un gump.
- `Ydst` - Coordinata Y mondiale della destinazione, 0..65535.
- `y` - Coordinata Y mondiale della destinazione, 0..65535.
- `Optimized` - true consente transizioni diagonali; false lascia quattro direzioni diritte in questa forma compatibile. Questo è diverso dal significato ottimizzato di MoveXY.
- `Accuracy` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in essa. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.

## Valore restituito

Matrice di record `[x,y,z]`, ogni campo è un int. `[0]` dell'array esterno è il punto iniziale; l'ultima voce rientra nella tolleranza target specificata. Il numero di passaggi è ArrayLength(percorso)-1 solo per un array non vuoto. Un array vuoto `[]` significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.

## Comportamento

- La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per eseguire, utilizzare NewMoveXY/MoveXYZ e controllare il proprio risultato.
- La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente.
- Non più di 4096 nodi aperti e non più di 4096 passi. Il limite di lavoro può risultare in una matrice vuota anche se è presente un percorso lungo e complesso; dividere i percorsi lunghi in sezioni.
- Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco.
- La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server.
- SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea degli elenchi di runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione iniziale valida.
- La carta attuale, la fonte X/Y/Z e il bersaglio Z vengono presi dal personaggio. Tolleranza Z=255. Non sono presenti filtri mobili/statici aggiuntivi o autorizzazioni per porte chiuse nel formato a quattro argomenti.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Scopri il numero di passaggi: script diretto

**Parametri e flusso di esecuzione:**

- Xdst: cinque celle a est; Ydst ex; Ottimizzato=true; Precisione=0.
- il conteggio include il punto di partenza. La sottrazione 1 viene eseguita solo dopo aver verificato la presenza di un array non vuoto.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Enumerare le coordinate del percorso - funzione dello script

**Parametri e flusso di esecuzione:**

- Obiettivo 1445/1690; Ottimizzato=false esclude le diagonali; Precisione=1 risolve la cella più vicina nel quadrato di tolleranza.
- punto[0]/[1]/[2] - X/Y/Z. Non è graphic, serial o di tipo superficiale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Controlla il percorso prima del comando di spostamento individuale - Classe di script

**Parametri e flusso di esecuzione:**

- La prima squadra conta solo il percorso. Il secondo controlla/esegue nuovamente il movimento, callback=0, timeout=5000.
- Se devi solo andare, il preliminare GetPathArray è facoltativo e aggiunge lavoro.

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
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
