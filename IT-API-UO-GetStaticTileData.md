[Українська](API-UO-GetStaticTileData) · [Русский](RU-API-UO-GetStaticTileData) · [English](EN-API-UO-GetStaticTileData) · [Deutsch](DE-API-UO-GetStaticTileData) · [Français](FR-API-UO-GetStaticTileData) · [Italiano](IT-API-UO-GetStaticTileData) · [Español](ES-API-UO-GetStaticTileData) · [繁體中文](ZH-TW-API-UO-GetStaticTileData) · [日本語](JA-API-UO-GetStaticTileData) · [한국어](KO-API-UO-GetStaticTileData)

# UO.GetStaticTileData

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

Legge la voce di riferimento esteso statico graphic da Tiledata.

## Parametri

- `Tile` è una voce Grafica/type, non serial e non un indice all'interno di una cella. La tabella statica viene selezionata dal nome del comando stesso.

## Valore restituito

Matrice di campi 17 per graphic validi. Tutti i campi int tranne il nome (string):

- `[0] graphic` — Registrazioni graphic/type.
- `[1] flags` - bit flag 32 di ordine basso.
- `[2] name` - nome da Tiledata (string).
- `[3] weight` — peso dai dati delle piastrelle.
- `[4] layer`: numero del livello dell'apparecchiatura.
- `[5] count` è il campo Count di Tiledata, non il numero di elementi nel mondo.
- Animazioni `[6] animId` - ID.
- `[7] hue` — hue da Tiledata.
- `[8] lightIndex` — indice della sorgente luminosa.
- `[9] height` - altezza graphic, non altezza mondiale Z.
- `[10] wet` — 1 se installato bagnato, altrimenti 0.
- `[11] impassable` — 1 se impraticabile, altrimenti 0.
- `[12] surface` — 1 se di superficie, altrimenti 0.
- `[13] foliage` — 1 se fogliame, altrimenti 0.
- `[14] door` — 1 se porta, altrimenti 0.
- `[15] wall` — 1 se muro, altrimenti 0.
- `[16] container` — 1 se contenitore, altrimenti 0.

Per un graphic non valido non ci sono proprietà di riferimento: viene restituito un breve array `[переданный graphic, 0, ""]`. Controlla l'intera lunghezza prima di leggere le proprietà. Questo non è un record Pascal o un elenco di oggetti.

## Comportamento

- Il comando legge Tiledata e non richiede un elemento con quello graphic nel mondo. I flag descrivono la risorsa; il risultato non sostituisce un controllo completo del percorso.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi il nome della voce - script diretto

**Parametri e flusso di esecuzione:**

- Tile è il numero graphic della tabella selezionata.
- data[2] contiene il nome. Il controllo della lunghezza separa una voce completa da una voce breve di un graphic non valido.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Controlla Flag booleano individuale - Funzione script

**Parametri e flusso di esecuzione:**

- data[11] è un campo invalicabile separato: 1 (condizione soddisfatta), 0 (condizione non soddisfatta).
- Questo controllo non tiene conto degli altri oggetti nella cella o delle abilità del personaggio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Stampa graphic e la maschera di flag generale - classe di script

**Parametri e flusso di esecuzione:**

- data[0] ripete il graphic trasmesso, data[1] è una maschera di flag generale.
- La maschera può contenere più bit contemporaneamente; il suo valore numerico non è serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
