[Українська](API-UO-CountGround) · [Русский](RU-API-UO-CountGround) · [English](EN-API-UO-CountGround) · [Deutsch](DE-API-UO-CountGround) · [Français](FR-API-UO-CountGround) · [Italiano](IT-API-UO-CountGround) · [Español](ES-API-UO-CountGround) · [繁體中文](ZH-TW-API-UO-CountGround) · [日本語](JA-API-UO-CountGround) · [한국어](KO-API-UO-CountGround)

# UO.CountGround

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

Esegue una ricerca e riassume le unità degli elementi trovati.

## Parametri

- `type` - Grafico/type di un articolo (es. 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `ObjType` - Grafico/type di un articolo (es. 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `color` — Tonalità dell'oggetto; -1 o 0xFFFF - qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è 1.
- `Color` — Tonalità dell'oggetto; -1 o 0xFFFF - qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è 1.

## Valore restituito

int — somma massima(1, Importo) degli elementi trovati; Ogni cellulare aggiunge 1. 0 nessuna corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount, FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

## Comportamento

- Count, con uno o due argomenti, cerca gli oggetti di proprietà di self, inclusi equipaggiamento e borse annidate. CountGround cerca sempre i terreni, inclusi i cellulari corrispondenti, ma escludendo self.
- Count(type,color,serial) ignora i bag nidificati, CountEx(type,color,serial) - dirige solo i contenuti. I vincoli FindDistance/FindVertical si applicano ai terreni; Ignore si applica agli oggetti trovati.
- Il risultato dipende dal contenuto dei contenitori già ricevuti. Non è prevista l'apertura automatica o la richiesta del server per l'inventario completo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Calcola unità d'oro - script diretto

**Parametri e flusso di esecuzione:**

- type=0x0EED, colore=-1. L'area è la terra accanto al personaggio.
- Un piede da 1000 unità dast=1000, non 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

### 2. Mostra unità e numero di oggetti separatamente - Funzione script

**Parametri e flusso di esecuzione:**

- FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
- Due pile di 50 producono 2 oggetti e 100 unità.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. Continuare solo se la quantità è sufficiente - classe scenario

**Parametri e flusso di esecuzione:**

- 100 è la soglia delle unità in questo esempio.
- Si tratta di un controllo istantaneo, non di una prenotazione di articoli. Le quantità possono variare tra la revisione e il trasferimento.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
