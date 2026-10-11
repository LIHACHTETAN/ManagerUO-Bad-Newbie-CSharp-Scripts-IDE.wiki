[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Ground();
```

Restituisce un designatore di terreno speciale per il parametro del contenitore di ricerca o la destinazione del trasferimento.

## Parametri

Non ci sono parametri.

## Valore restituito

int, sempre 0. Questo zero è un designatore di terreno valido, non false, non un errore di ricerca, non l'elemento ID, graphic, numero di mappa o coordinata. Non selezionare Ground() come segno di successo; controlla il risultato della ricerca o del trasferimento a cui è stato passato questo valore.

## Comportamento

- Non ci sono parametri. La stessa chiamata Ground() non cerca nulla, non sposta nulla, non apre la destinazione, non invia pacchetti e non modifica i risultati della ricerca precedente. Prima di entrare in gioco restituisce anche 0.
- Invia i comandi FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx o MoveItem alla posizione del contenitore/destinazione. La ricerca vede gli oggetti del mondo caricati, ma non carica le celle distanti. Per il trasferimento a terra, X/Y/Z sono le coordinate mondiali, non i pixel della finestra del contenitore.
- FindType(type, colore) appare ancora nell'inventario: il secondo parametro è colore. Per la terra, scrivi FindType(type, colore, UO.Ground()). Nel vecchio compact FindType/MoveItem il numero -1 indica l'inventario; in compatibile FindTypeEx/FindTypesArrayEx/CountEx - 1 è consentito anche come terra. Utilizzare UO.Ground() o il nome esplicito ground, non trasferire designazioni numeriche tra comandi diversi senza verifica.
- Le differenze di notazione tra i comandi e gli esempi precedenti descrivono questo client.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi il simbolo della terra - scrittura diretta

**Parametri e flusso di esecuzione:**

- la destinazione riceve int 0, Print emette questo numero. La chiamata in sé non butta via nulla.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2. Trova una pila d'oro a terra - funzione script

**Parametri e flusso di esecuzione:**

- 0x0EED - grafica dorata; il secondo -1 significa qualsiasi hue. Ground() imposta una ricerca nel mondo, false disabilita la ricorsione del contenitore. FindTypeEx restituisce uno serial o 0 se non ci sono risultati. != 0 controlla questo serial. Vengono utilizzati l'attuale FindDistance/FindVertical e l'elenco Ignore.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione completa per trovare due grafici sulla terra - classe di script

**Parametri e flusso di esecuzione:**

- FindGroundTypes(firstType, secondType, raggio, altezza) cerca oro 0x0EED e perla nera 0x0F7A con raggio=5 e altezza=10. dichiarando la variabile tipi[1] si creano due celle; colori[0] e contenitori[0] - uno ciascuno. L'intero stack conta come un risultato; tipi/colori sono alternativi, i contenitori che si intersecano non duplicano ID. La funzione restituisce l'array salvato serial; Infine ripristina entrambi i limiti. Uscite principali ogni ID. Il codice funzione è riportato per intero.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4. Sposta un oggetto conosciuto nella cella di un personaggio - script diretto

**Parametri e flusso di esecuzione:**

- Sostituisci 0x40001001 con serial di un articolo disponibile. IsObjectExists controlla innanzitutto l'oggetto caricato. MoveItem(oggetto, importo, destinazione, X, Y, Z): importo=0 - l'intero stack, Ground() - terra, GetX/GetY/GetZ - la cella del mondo del personaggio. il risultato è 1 se il cliente ha accettato la richiesta di trasferimento, altrimenti 0. Questo è il risultato di MoveItem, non Ground(), e non una conferma di consegna dal server.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
