[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Esegue una ricerca e riassume le unità degli elementi trovati.

## Parametri

- `type` - Grafico/type di un articolo (es. 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `ObjType` - Grafico/type di un articolo (es. 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `color` — Tonalità dell'oggetto; -1 o 0xFFFF - qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è 1.
- `Color` — Tonalità dell'oggetto; -1 o 0xFFFF - qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è 1.
- `container` - In Count(type,colore,contenitore): my o numerico -1 - tutti gli articoli il cui proprietario principale è self (inclusi equipaggiamento e borse nidificate); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx prende backpack e nomina AddObject; il nome sconosciuto causa un errore di script. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.
- `Container` - In Count(type,colore,contenitore): my o numerico -1 - tutti gli articoli il cui proprietario principale è self (inclusi equipaggiamento e borse nidificate); backpack/serial — the contents of the specified container are recursive; UO.Ground(), explicit 0/"0", ground or 1 - items and Mobile on the ground. In CountEx the numeric -1 and 0xFFFFFFFF also mean ground, but the concrete serial only means direct content. CountEx prende backpack e nomina AddObject; il nome sconosciuto causa un errore di script. Check the resulting serial before calling: an explicit null selects the ground rather than the missing container.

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

- type=0x0EED, colore=-1. Area - zaino; considerare la differenza di ricorsività Count/CountEx.
- Un piede da 1000 unità dast=1000, non 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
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
    var units = UO.Count(0x0EED, -1, "backpack");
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
        var units = UO.Count(0x0EED, -1, "backpack");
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
