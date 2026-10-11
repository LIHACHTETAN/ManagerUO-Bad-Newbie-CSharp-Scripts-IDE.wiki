[Українська](API-UO-GetMultiPartsAtPosition) · [Русский](RU-API-UO-GetMultiPartsAtPosition) · [English](EN-API-UO-GetMultiPartsAtPosition) · [Deutsch](DE-API-UO-GetMultiPartsAtPosition) · [Français](FR-API-UO-GetMultiPartsAtPosition) · [Italiano](IT-API-UO-GetMultiPartsAtPosition) · [Español](ES-API-UO-GetMultiPartsAtPosition) · [繁體中文](ZH-TW-API-UO-GetMultiPartsAtPosition) · [日本語](JA-API-UO-GetMultiPartsAtPosition) · [한국어](KO-API-UO-GetMultiPartsAtPosition)

# UO.GetMultiPartsAtPosition

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetMultiPartsAtPosition(object? arg0, object? arg1);
```

Legge i componenti delle case nella cella del mondo specificata.

## Parametri

- `X` — Coordinata del mondo X della cella della mappa corrente, non l'offset all'interno della casa.
- `Y` — Coordinata mondiale Y della cella. Vengono restituiti i componenti di tutte le case caricate in questa cella, a tutte le altezze Z.

## Valore restituito

Matrice<Matrice<int>>. Ogni riga contiene i campi 9: [0] graphic/type componenti, [1] hue, [2] mondo X, [3] mondo Y, [4] mondo Z, [5] multiOffsetX - offset X da multi, [6] multiOffsetY - offset Y, [7] multiOffsetZ - offset Z, [8] multiSerial - serial a casa. Nessun componente: array vuoto. La grafica non è ID; I singoli componenti statici non hanno qui il proprio serial.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array - array con indici a partire da 0. Salvalo in var, controlla ArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Vengono restituiti i componenti noti e non eliminati HouseManager. Mappe statiche e terreni separati non sono inclusi in questo elenco. Le righe sono un'istantanea; l'ordine fisso o l'ordinamento Z non sono promessi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Conteggio componenti: script diretto

**Parametri e flusso di esecuzione:**

- X/Y: la posizione attuale del personaggio.
- La lunghezza è il numero di componenti, non la loro altezza o il numero di case.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Leggi graphic e posizione del primo componente - funzione script

**Parametri e flusso di esecuzione:**

- parts[0] è la prima riga dell'array. Il suo [0] - type, [2]/[3]/[4] - mondo X/Y/Z.
- Gli indici [5]/[6]/[7] contengono invece offset relativi.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Componenti di attraversamento e proprietari di output - Classe di script

**Parametri e flusso di esecuzione:**

- [8] è serial a casa, [7] è l'offset dei componenti Z.
- Non passare part[0] a un comando che prevede serial a casa: si tratta di graphic di un componente separato.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
