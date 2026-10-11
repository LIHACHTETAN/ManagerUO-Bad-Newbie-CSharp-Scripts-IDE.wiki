[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Move();
```

Legge se esiste un percorso automatico o passaggi di caratteri non ancora completati.

## Parametri

Non ci sono parametri.

## Valore restituito

int 1 — Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - mancano entrambi o il personaggio non è caricato. Questo non è il numero di passi, il risultato del raggiungimento di un obiettivo precedente o il segno di come si tiene premuto il mouse.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Il comando legge solo lo stato. Se il risultato è diverso da zero, viene aggiornato il timer compatibile TicksAnim. Vengono conteggiati anche i passaggi richiesti dal mouse/tasti mentre rimangono in coda.
- Per interrompere il percorso automatico, utilizzare MoverStop. MoveOff controlla altri passaggi della tastiera.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra stato - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- 0 non dimostra che l'obiettivo sia stato raggiunto: il percorso avrebbe potuto essere cancellato.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2. Attendi sicuramente lo stop - funzione script

**Parametri e flusso di esecuzione:**

- 100 attende oltre 50 ms imposta il limite approssimativo di 5 secondi.
- Effettuare questa prova non avvia né arresta di per sé il movimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Interrompi percorso attivo - Classe script

**Parametri e flusso di esecuzione:**

- Move() controlla l'attività, MoverStop() rimuove il percorso.
- I pacchetti già inviati possono ancora essere confermati dal server.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
