[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Legge le proprietà strutturate: cliloc ID e i parametri di ciascuna voce OPL.

## Parametri

- `ObjID` — Richiesto l'oggetto serial/ID, non type e non cliloc. Accetta int, stringa decimale/esadecimale, self, backpack, lasttarget, trovaelemento o nome AddObject. 0 significa nessun oggetto.

## Valore restituito

Array<Array> è un singolo snapshot di righe di proprietà. Ogni riga è uguale a [clilocID:int, parametri:Array<string>]. righe[i][0] è il numero del messaggio localizzato, righe[i][1] è un array di parametri. ArrayLength(righe) — numero di proprietà; ArrayLength(parametri) — il numero di parametri per una proprietà. Un array vuoto se ObjID=0 o nessun record ricevuto. Questo non è un elenco di elementi ID o un testo finito.

## Comportamento

- La voce della cache viene restituita immediatamente. Se manca OPL, le proprietà vengono interrogate con un'attesa fino a 120 ms; annullando la procedura si interrompe l'attesa. Il noto vuoto OPL non provoca anticipazione.
- Le schede di servizio iniziali vengono saltate come in ClilocLoader. I parametri interni vuoti salvano le posizioni; #Il numero viene salvato come stringa per la successiva localizzazione. I parametri sconosciuti producono un array vuoto.
- La modifica dell'array restituito non modifica la cache del client. Per il testo utilizzare GetTooltip/GetCliloc; per tradurre una riga - GetClilocByID(clilocID, parametri).

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Visualizza tutti i numeri delle proprietà - script diretto

**Parametri e flusso di esecuzione:**

- ObjID=lasttarget — oggetto. righe contiene proprietà, i è l'indice da 0. row[0] è cliloc, non serial.
- Il ciclo fallisce su un array vuoto. Ogni record viene elaborato una volta.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Traduci ogni record con i suoi parametri - funzione script

**Parametri e flusso di esecuzione:**

- GetClilocByID riceve clilocID=riga[0] e matrice di sostituzione=riga[1].
- I parametri sono mantenuti in ordine. Non passare l'intera riga invece di un array di parametri.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ottieni il parametro numerico di una proprietà nota: classe di script

**Parametri e flusso di esecuzione:**

- voluto - esempio di proprietà ID; sostituire con il cliloc desiderato. args[0] è il primo parametro, inizialmente string.
- Il numero di parametri e il formato numerico vengono controllati prima di Val. Il parametro può essere testo o un collegamento #cliloc.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
