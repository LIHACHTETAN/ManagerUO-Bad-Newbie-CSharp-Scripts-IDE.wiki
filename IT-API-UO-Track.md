[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Crea o rimuove una freccia locale alle coordinate. Aiuta a segnare il luogo del ritorno. Non attiva l'abilità Tracciamento, non cerca creature e non muove il personaggio.

## Parametri

- `flag` — 0 — rimuove la freccia locale; qualsiasi altro intero - spettacolo. UO.Track() e UO.Track(1) posizionalo nell'attuale X/Y del personaggio. UO.Track(1, x, y) lo posiziona nel punto indicato; UO.Track(0, x, y) ignora le coordinate. Il modulo a due parametri non è incluso nel API registrato.
- `flagRaw` — 0 — rimuove la freccia locale; qualsiasi altro intero - spettacolo. UO.Track() e UO.Track(1) posizionalo nell'attuale X/Y del personaggio. UO.Track(1, x, y) lo posiziona nel punto indicato; UO.Track(0, x, y) ignora le coordinate. Il modulo a due parametri non è incluso nel API registrato.
- `x` - Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.
- `y` - Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.

## Valore restituito

void - nessun valore; il comando non restituisce il successo della mossa o bool. Viene modificato solo il token locale.

## Comportamento

- Il server e le frecce locali vengono archiviate separatamente. Track(0) non rimuove la freccia del server. Senza grafica, il marcatore viene salvato e appare all'apertura della finestra. La chiusura della finestra di gioco non rimuove i segnalini; interrompere la connessione li cancella. Il server può spostare o rimuovere la sua freccia. Le coordinate non dimostrano che l’obiettivo è raggiungibile.
- Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.
- 0 — rimuove la freccia locale; qualsiasi altro intero - spettacolo. UO.Track() e UO.Track(1) posizionalo nell'attuale X/Y del personaggio. UO.Track(1, x, y) lo posiziona nel punto indicato; UO.Track(0, x, y) ignora le coordinate. Il modulo a due parametri non è incluso nel API registrato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Applicazione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- UO.Track() ricorda il punto attuale: dopo essere usciti, la freccia punta indietro. Il punto non viene aggiornato automaticamente dopo il carattere.

```csharp
UO.Track();
```

### 2. Condizioni del gioco - funzione scenario

**Parametri e flusso di esecuzione:**

- Mostra una freccia locale verso 1450,1690 sulla mappa corrente. Se sei già all'interno di un quadrato, Track(0) lo rimuove. Sostituisci le tue coordinate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La funzione MarkIfDistant utilizza gli stessi X/Y e la stessa distanza: se il bersaglio è più lontano di due celle, inserisce una freccia, altrimenti la rimuove. L'intera funzione è mostrata di seguito; non c'è movimento o aspettativa di realizzazione qui.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
