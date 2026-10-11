[Українська](API-UO-InParty) · [Русский](RU-API-UO-InParty) · [English](EN-API-UO-InParty) · [Deutsch](DE-API-UO-InParty) · [Français](FR-API-UO-InParty) · [Italiano](IT-API-UO-InParty) · [Español](ES-API-UO-InParty) · [繁體中文](ZH-TW-API-UO-InParty) · [日本語](JA-API-UO-InParty) · [한국어](KO-API-UO-InParty)

# UO.InParty

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.InParty();
```

Verifica la presenza di un gruppo corrente in base allo stato Party del client.

## Parametri

Non ci sono parametri.

## Valore restituito

int 1 — nel Partito è noto un leader serial diverso da zero. int 0 - non c'è un leader. Questo non è il numero di partecipanti o l'indice del tuo personaggio nell'elenco.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questo client controlla Party.Leader, non solo il numero di righe di elenco non vuote. Se l'invito viene accettato, lo stato cambierà dopo l'aggiornamento del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Script fork basato sulla presenza del gruppo - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti. Viene controllato il gruppo del personaggio corrente.
- Il team non crea un gruppo e non accetta l'invito.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Salva stato una volta - Funzione script

**Parametri e flusso di esecuzione:**

- inParty è numerico bool, non il numero di partecipanti.
- Il riutilizzo di una variabile non rilegge il gruppo modificato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

### 3. Attendi un aggiornamento non più di alcuni controlli: classe di script

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 200 ms; Il ciclo è limitato a circa due secondi più l'esecuzione del comando.
- L'attesa non invia inviti né garantisce l'appartenenza al gruppo.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
