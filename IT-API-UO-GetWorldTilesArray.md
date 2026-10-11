[Українська](API-UO-GetWorldTilesArray) · [Русский](RU-API-UO-GetWorldTilesArray) · [English](EN-API-UO-GetWorldTilesArray) · [Deutsch](DE-API-UO-GetWorldTilesArray) · [Français](FR-API-UO-GetWorldTilesArray) · [Italiano](IT-API-UO-GetWorldTilesArray) · [Español](ES-API-UO-GetWorldTilesArray) · [繁體中文](ZH-TW-API-UO-GetWorldTilesArray) · [日本語](JA-API-UO-GetWorldTilesArray) · [한국어](KO-API-UO-GetWorldTilesArray)

# UO.GetWorldTilesArray

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Legge i record estesi al suolo, i record fuori terra e gli oggetti del mondo caricati nell'area selezionata.

## Parametri

- `minX` — Il primo bordo X del rettangolo, incluso; 0…65535.
- `minY` — Il primo bordo Y del rettangolo, incluso; 0…65535.
- `maxX` — Secondo confine X incluso; la più piccola/più grande delle due X viene selezionata automaticamente.
- `maxY` — Secondo confine Y incluso; la più piccola/più grande delle due Y viene selezionata automaticamente.
- `map` — Numero della carta. Se questo argomento non è presente nel modulo selezionato, viene utilizzata la mappa corrente. Il vero client legge solo i riquadri dalla mappa attualmente caricata.

## Valore restituito

Matrice di record. Ogni elemento result[i] ha il seguente formato:

Matrice di campi 11 di un record; gli indici iniziano con 0:

- `[0] kind` — string: "terra", "statico" o "object".
- `[1] serial` - int: serial voce dinamica; per terra/statico è 0.
- `[2] graphic` - int: grafica type.
- `[3] x`, `[4] y` - int: coordinate mondiali della cella.
- `[5] z` - int: l'altezza della base nel mondo.
- `[6] hue` - int: colore, vicino al suolo 0.
- `[7] flags` - int: bit 32 bassi di flag di Tiledata.
- `[8] name` - string: nome da Tiledata.
- `[9] layer` - int: strato di attrezzature da Tiledata, vicino al suolo 0; non un indice statico.
- `[10] height` - int: altezza graphic dai dati piastrellati, vicino al suolo 0; non la coordinata Z.

ArrayLength(risultato) - il numero di record, non il numero di celle e non il numero di passaggi del percorso. Il risultato potrebbe essere vuoto. Un x/y può avere più voci con diversi Z. The entry "object" has serial; la voce "statico" non ha un serial utilizzabile.

## Comportamento

- I dati si riferiscono alla mappa attualmente caricata. Un'altra carta o cella irraggiungibile risulta in un array vuoto. Le query dirette sui riquadri possono inoltre segnalare mancate corrispondenze della mappa; GetWorldCell e GetWorldTilesArray restituiscono immediatamente un array vuoto senza tale messaggio.
- Gli indici degli array iniziano con 0. Controllare ArrayLength prima di leggere il campo. Z sta per altitudine mondiale; layer è la proprietà dell'attrezzatura da Tiledata e indice è il numero di serie della voce della cella.
- La parte statica utilizza GetStaticTiles: la sua selezione attuale include anche Multi/Item. Un oggetto mondiale può inoltre apparire come "object" con serial; Non trattare ogni voce come un elemento unico.
- GetWorldTilesArray limita la regione delle celle 1 000 000. Il superamento delle coordinate esterne a 0…65535/mappa esterna a 0…255 provoca un errore di comando anziché un array parziale. Per sondaggi frequenti, scegli una piccola area.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Contare ed elencare i record: script diretto

**Parametri e flusso di esecuzione:**

- GetWorldCell legge una cella; GetWorldTilesArray in questo esempio legge il quadrato 3×3 con i bordi abilitati.
- cellule[i] è un array nidificato. piastrella[0] - categoria, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Mostra solo le voci con l'elemento serial - funzione script

**Parametri e flusso di esecuzione:**

- L'area viene selezionata in base alle coordinate, non al contenitore.
- Il controllo kind="object" separa gli articoli seriali da quelli di massa/statici; [1] contiene serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Selezionare Record all'altezza del carattere - Classe script

**Parametri e flusso di esecuzione:**

- tile[5] e GetZ() vengono confrontati nelle stesse unità di altezza del mondo.
- Uguaglianza Z filtra la base, ma non significa transitabilità o corrispondenza dell'intero pavimento.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
