[Українська](API-UO-GetQuestArrow) · [Русский](RU-API-UO-GetQuestArrow) · [English](EN-API-UO-GetQuestArrow) · [Deutsch](DE-API-UO-GetQuestArrow) · [Français](FR-API-UO-GetQuestArrow) · [Italiano](IT-API-UO-GetQuestArrow) · [Español](ES-API-UO-GetQuestArrow) · [繁體中文](ZH-TW-API-UO-GetQuestArrow) · [日本語](JA-API-UO-GetQuestArrow) · [한국어](KO-API-UO-GetQuestArrow)

# UO.GetQuestArrow

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? arg0);
```

Legge la posizione della freccia dell'attività del server. Consente allo script di sapere dove punta la freccia ricevuta dal server; non legge il comando Track.

## Parametri

- `point` - Segnaposto opzionale deprecato. La forma UO.GetQuestArrow(point) viene mantenuta per compatibilità; l'argomento non viene letto o modificato. Usa UO.GetQuestArrow() e il suo array di ritorno.

## Valore restituito

Array [esiste, x, y], esattamente tre numeri interi. [0] - 1 (true), se è presente la freccia del server, altrimenti 0 (false); [1] - X, [2] - Y. Senza freccia [0, 0, 0]. Solo il campo [0] è un attributo logico; l'intero array non è bool. Se sono presenti più frecce, viene letta la prima salvata, non è possibile scegliere con ID.

## Comportamento

- Il server e le frecce locali vengono archiviate separatamente. Track(0) non rimuove la freccia del server. Senza grafica, il marcatore viene salvato e appare all'apertura della finestra. La chiusura della finestra di gioco non rimuove i segnalini; interrompere la connessione li cancella. Il server può spostare o rimuovere la sua freccia. Le coordinate non dimostrano che l’obiettivo è raggiungibile.
- Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.
- Segnaposto facoltativo deprecato. La forma UO.GetQuestArrow(point) viene mantenuta per compatibilità; l'argomento non viene letto o modificato. Usa UO.GetQuestArrow() e il suo array di ritorno.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Applicazione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Per prima cosa viene controllato [0]; allora [1]/[2] può essere letto come X/Y. Non passare l'intero array come serial o bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Condizioni del gioco - funzione scenario

**Parametri e flusso di esecuzione:**

- Copia le coordinate della freccia del server sul marker locale Track. Questo non è un movimento. Se il server successivamente sposta la freccia, quella locale rimarrà nello stesso punto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- ArrowDistance restituisce la distanza UO.GetDistance(x,y) dal punto del server o −1 se non è presente alcuna freccia. A una distanza massima di due celle viene rimosso solo il Track locale, rimane la freccia del server.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
