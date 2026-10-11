[Українська](API-UO-NumGumpRadiobutton) · [Русский](RU-API-UO-NumGumpRadiobutton) · [English](EN-API-UO-NumGumpRadiobutton) · [Deutsch](DE-API-UO-NumGumpRadiobutton) · [Français](FR-API-UO-NumGumpRadiobutton) · [Italiano](IT-API-UO-NumGumpRadiobutton) · [Español](ES-API-UO-NumGumpRadiobutton) · [繁體中文](ZH-TW-API-UO-NumGumpRadiobutton) · [日本語](JA-API-UO-NumGumpRadiobutton) · [한국어](KO-API-UO-NumGumpRadiobutton)

# UO.NumGumpRadiobutton

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

Imposta lo stato di un pulsante di opzione in un server gump per indice.

## Parametri

- `GumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.
- `RadiobuttonID` - int - l'esatto elemento ID dalla descrizione del gump. Questo non è il numero di serie dell'elemento; la ID mancante non viene sostituita con un indice.
- `Value` — int — 1 abilita/seleziona, 0 disabilita. Vengono riconosciuti anche i valori numerici diversi da zero, true e check. Si consigliano 0 e 1.

## Valore restituito

int (bool) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde a quello specificato; 0 se l'indice non è valido, manca il tipo ID/elemento, oppure se il campo non ha assunto un valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Cambia lo stato locale. I campi e i pulsanti di opzione selezionati vengono inviati seguiti dalla risposta del pulsante.
- La selezione di un pulsante di opzione deseleziona il pulsante di opzione adiacente dello stesso gruppo; le caselle di controllo regolari sono indipendenti.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Imposta il valore e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- 0 — indice della finestra; 33 — RadiobuttonID esatto; 1 - nuovo valore. Sostituisci 33 con ID del tuo gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Cancella valore - Funzione script

**Parametri e flusso di esecuzione:**

- 0 cancella il campo o lo deseleziona. Viene restituito l'esito positivo della modifica, non il nuovo valore del campo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3. Compila prima di rispondere - Classe di script

**Parametri e flusso di esecuzione:**

- 100 - esempio di conferma ButtonID del server; deve essere sostituito ID della tua finestra. Da 0 a SendGumpSelect(0,100) è l'indice della finestra.
- La risposta può chiudere il gump e cambiare gli indici. inviato significa invio locale, risultato di un'operazione non confermata dal server.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
