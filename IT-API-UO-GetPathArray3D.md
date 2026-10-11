[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Calcola una matrice del percorso completo tra due punti nel mondo con controllo dell'altezza e filtri aggiuntivi.

## Parametri

- `startX` - Mondo iniziale X, 0..65535.
- `startY` - Mondo iniziale Y, 0..65535.
- `startZ` — Altezza iniziale -128..127.
- `finishX` — Obiettivo del mondo X, 0..65535.
- `finishY` — Obiettivo del mondo Y, 0..65535.
- `finishZ` — Altezza target -128..127.
- `map` — Numero della carta attualmente caricata, ad esempio UO.WorldNum(). L'altra mappa fornisce un array vuoto che include la corrispondenza X/Y/Z.
- `accuracyXY` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in essa. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y precisi.
- `accuracyZ` — Tolleranza altezza: abs (Z effettiva - Z richiesta), limitata da 0..255. Lo zero richiede un'altitudine precisa; 255 disabilita virtualmente il limite Z.
- `run` - Flag di esecuzione compatibile richiesto. La richiesta non sposta nulla; in questo formato, Ottimizzato è sempre true, quindi l'esecuzione non modifica la sequenza di celle o il numero di passaggi.
- `maxSteps` — Limite facoltativo sul numero di bordi del percorso, senza punto iniziale. 0/negativo/assente utilizza il limite generale 4096. Qui vengono considerate le cellule, in contrasto con i cambiamenti osservati in NewMoveXY.
- `maxDistance` — Limite opzionale sulla distanza iniziale max(abs(dx),abs(dy)) dal bersaglio. 0/absence lo disabilita. Questa non è la deviazione consentita durante l'attraversamento e non la lunghezza del percorso trovato.
- `avoidMobiles` - true esclude i caratteri caricati X/Y, eccetto self, tramite snapshot all'inizio della chiamata; L'altezza di questo filtro non viene presa in considerazione. L'impostazione predefinita è false. Si applica ancora il normale controllo di autorizzazione del cliente.
- `avoidStatics` - true esclude una cella con qualsiasi ingresso statico, anche attraversabile o ad altezza diversa. L'impostazione predefinita è false. Si tratta di un filtro rigoroso e non solo di un divieto di muri invalicabili.
- `allowDoors` - true consente un tentativo di percorso attraverso una tessera porta trovata, anche se la porta chiusa fallisce il normale controllo. L'impostazione predefinita è false. La porta non si apre; accesso, Z e permeabilità dovranno essere ricontrollati in fase di esecuzione.
- `allowDiagonal` - true/assente consente otto direzioni con controllo dell'angolo; false - solo quattro direzioni in avanti.

## Valore restituito

Matrice di record `[x,y,z]`, ogni campo è un int. `[0]` dell'array esterno è il punto iniziale; l'ultima voce rientra nella tolleranza target specificata. Il numero di passaggi è ArrayLength(percorso)-1 solo per un array non vuoto. Un array vuoto `[]` significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.

## Comportamento

- La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per eseguire, utilizzare NewMoveXY/MoveXYZ e controllare il proprio risultato.
- La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente.
- Non più di 4096 nodi aperti e non più di 4096 passi. Il limite di lavoro può risultare in una matrice vuota anche se è presente un percorso lungo e complesso; dividere i percorsi lunghi in sezioni.
- Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco.
- La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server.
- SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea degli elenchi di runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione iniziale valida.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Percorso alla stessa altezza con tolleranza precisa - scrittura diretta

**Parametri e flusso di esecuzione:**

- I primi tre valori sono gli originali X/Y/Z; i prossimi tre sono lo scopo.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 richiedono una posizione precisa. run=false non attiva la camminata.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Tutti i parametri con filtri sono una funzione di script

**Parametri e flusso di esecuzione:**

- Obiettivo 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true rimane un flag di compatibilità.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. L'array potrebbe essere vuoto.
- L'altezza delle porte è un presupposto di pianificazione; non vi è alcuna garanzia di apertura e passaggio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Leggi l'ultimo punto raggiunto - Classe di script

**Parametri e flusso di esecuzione:**

- accuracyXY=2/accuracyZ=5 risolve il punto adatto più vicino; maxSteps=100.
- last è l'ultima voce nel piano, non la posizione attuale del personaggio. La squadra non lo sposta.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
