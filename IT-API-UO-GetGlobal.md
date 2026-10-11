[Українська](API-UO-GetGlobal) · [Русский](RU-API-UO-GetGlobal) · [English](EN-API-UO-GetGlobal) · [Deutsch](DE-API-UO-GetGlobal) · [Français](FR-API-UO-GetGlobal) · [Italiano](IT-API-UO-GetGlobal) · [Español](ES-API-UO-GetGlobal) · [繁體中文](ZH-TW-API-UO-GetGlobal) · [日本語](JA-API-UO-GetGlobal) · [한국어](KO-API-UO-GetGlobal)

# UO.GetGlobal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetGlobal(object? arg0);
dynamic UO.GetGlobal(object? arg0, object? arg1);
```

## Parametri

- `name` - Nome in forma abbreviata. Il caso è importante: "Bottino" e "bottino" sono chiavi diverse. Questo non è un percorso di file.
- `GlobalRegion` - GlobalRegion - etichetta dell'area personalizzata, VarName - nome al suo interno; entrambi vengono convertiti in stringhe. In questa forma, il caso di entrambe le parti non è importante. Le etichette 0 e 1 sono valide, ma NON abilitano la condivisione tra profili e NON selezionano l'archiviazione del server. Non utilizzare il delimitatore di controllo U+001F in questi nomi.
- `VarName` - GlobalRegion - etichetta dell'area personalizzata, VarName - nome al suo interno; entrambi vengono convertiti in stringhe. In questa forma, il caso di entrambe le parti non è importante. Le etichette 0 e 1 sono valide, ma NON abilitano la condivisione tra profili e NON selezionano l'archiviazione del server. Non utilizzare il delimitatore di controllo U+001F in questi nomi.

## Valore restituito

Sempre string: GetGlobal(nome) restituisce la stringa memorizzata o "N/A" se manca la chiave. GetGlobal(GlobalRegion, VarName) restituisce effettivamente una stringa o "" se assente, sebbene registrato come object?. Questo non è bool o un numero recuperato automaticamente.

## Comportamento

- Il modulo breve e il modulo regionale sono due archivi indipendenti nello stato di runtime corrente. SetGlobal("x", valore) non scrive in GetGlobal(0, "x"). Lo snapshot include entrambi gli archivi, ma la chiamata stessa non salva il file: la scrittura su disco viene eseguita dal meccanismo di salvataggio del profilo. L'altro profilo non riceve automaticamente questi valori. La dichiarazione globale var/variabile e GList sono meccanismi separati.
- I mantenuti "N/A" (forma abbreviata) e "" (forma regionale) sono indistinguibili dall'assenza di uno GetGlobal. Per le impostazioni, seleziona valori validi diversi dall'indicatore di assenza o crea una chiave di presenza separata. Controlla prima la stringa, quindi converti il ​​numero.
- [UO.GetGlobal](IT-API-UO-GetGlobal) · [UO.SetGlobal](IT-API-UO-SetGlobal) · [UO.GListGet](IT-API-UO-GListGet)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. GetGlobal - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Ritardo: manual.delay - nome; 350/600 - millisecondi. GetGlobal legge la riga, IsNumeric la controlla prima di Val. UO.Wait mette in pausa solo questo script. L'esempio non modifica la velocità della rete.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. GetGlobal — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Modalità: manuale e raccolta - etichette di aree diverse; modalità - chiave. Leggendo MANUAL/MODE si trova la modalità manuale/modalità. Solo la modalità Nascondi attiva l'abilità Nascondersi; SetGlobal stesso non fa nulla nel gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetGlobal - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ReadDelay(nome, fallback) viene mostrato per intero: restituisce 350 ms di riserva per l'impostazione 50–5000 mancante, non numerica o fuori dall'intervallo. Il ciclo è limitato a tre tentativi di attesa, non infiniti.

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
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
