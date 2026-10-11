[Українська](API-UO-Time) · [Русский](RU-API-UO-Time) · [English](EN-API-UO-Time) · [Deutsch](DE-API-UO-Time) · [Français](FR-API-UO-Time) · [Italiano](IT-API-UO-Time) · [Español](ES-API-UO-Time) · [繁體中文](ZH-TW-API-UO-Time) · [日本語](JA-API-UO-Time) · [한국어](KO-API-UO-Time)

# UO.Time

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Time();
```

Legge l'ora locale del giorno del computer utilizzando il numero HHMMSS. Comodo per selezionare il tempo di funzionamento consentito, non per misurare la durata.

## Parametri

Non ci sono parametri.

## Valore restituito

int HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0. Zero è un tempo valido, non un errore o un flag logico false.

## Comportamento

- Non ci sono parametri, né moduli con argomenti. Le parentesi vuote leggono solo l'ora: la chiamata non attende, non avvia un timer o non invia pacchetti al gioco.
- RealTimeSource.Ora si legge DateTime.Ora: la data/ora locale del computer, non UTC, non l'ora dello shard e non l'orologio del gioco. Il fuso orario, l'ora legale e il cambio manuale dell'orologio influiscono sui risultati. Ogni chiamata cattura un momento diverso.
- Gli zeri iniziali non vengono conservati, così come i millisecondi non vengono conservati. Numericamente, 13:00:00 meno 12:59:59 dà 4041, anche se è passato un secondo. A mezzanotte il valore torna a zero.
- Non sottrarre i codici del calendario per calcolare il ritardo. Usa Timer() e due segni di una corsa. L'orologio del calendario potrebbe tornare indietro.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra campi temporali individuali - script diretto

**Parametri e flusso di esecuzione:**

- il timbro viene letto una volta per non mescolare secondi diversi. Int(timbro/10000) — ore; Int(timbro/100) MOD 100 — minuti; MOD 100 – secondi. Una stringa semplice non riempie i campi con zeri.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

### 2. Consenti serie solo nella fascia oraria serale - funzione script

**Parametri e flusso di esecuzione:**

- 180000 - 18:00:00 compreso; 220000 - 22:00:00 non compreso. Un controllo decide se continuare Main. Il palinsesto non è registrato e la serie non si avvia automaticamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Considera l'intervallo dopo la mezzanotte: lezione di scenario

**Parametri e flusso di esecuzione:**

- ClockInWindow(timbro,primo,ultimo) accetta HHMMSS valido. 230000..20000 significa da 23:00 compreso a 02:00 non compreso: OR tiene conto della mezzanotte. Confini uguali significano intervallo vuoto. Durante il periodo tranquillo, Main finisce; La funzione è data nella sua interezza.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
