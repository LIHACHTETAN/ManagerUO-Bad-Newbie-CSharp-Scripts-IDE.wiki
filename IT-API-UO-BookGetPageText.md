[Українська](API-UO-BookGetPageText) · [Русский](RU-API-UO-BookGetPageText) · [English](EN-API-UO-BookGetPageText) · [Deutsch](DE-API-UO-BookGetPageText) · [Français](FR-API-UO-BookGetPageText) · [Italiano](IT-API-UO-BookGetPageText) · [Español](ES-API-UO-BookGetPageText) · [繁體中文](ZH-TW-API-UO-BookGetPageText) · [日本語](JA-API-UO-BookGetPageText) · [한국어](KO-API-UO-BookGetPageText)

# UO.BookGetPageText

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.BookGetPageText(object? arg0);
```

Legge il testo di una pagina dell'ultimo libro aperto.

## Parametri

- `Page` — Numero di pagina da 1, non serial libro. Il limite superiore è il numero di pagine segnalate dal server.

## Valore restituito

string — righe di pagina separate da un carattere di nuova riga, senza righe vuote alla fine. Viene restituita una stringa vuota anche se la cartella di lavoro non è aperta, la pagina non è stata ancora ricevuta o il numero non è corretto. Ciò non indica che la pagina esiste o è scrivibile.

## Comportamento

- Innanzitutto, apri il libro desiderato utilizzando un'azione di gioco. I comandi utilizzano l'ultimo libro aperto: ID il libro non è accettato. Se hai più libri, assicurati di selezionare quello giusto. Get legge le pagine già caricate e non richiede la pagina mancante.
- Nel manager i contenuti del libro vengono memorizzati nella sessione e sono disponibili senza grafica. Chiudendo la finestra di gioco si salvano il libro e la bozza, riaprendola si ripristinano. La chiusura stessa di una cartella di lavoro la rimuove dalle cartelle di lavoro aperte; l'interruzione della connessione reimposta i libri del server.
- Le modifiche sono disponibili solo per il libro che stai modificando. La pagina non valida o il testo troppo lungo vengono rifiutati. BookSetText controlla tutte le pagine prima del primo invio: una pagina errata in ritardo non provoca una scrittura parziale.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Applicazione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Tutti gli esempi presuppongono che il libro richiesto sia già aperto, che le pagine richieste siano state ricevute e che il libro sia in fase di modifica per la registrazione. I numeri 1, 2 e 3 sono i numeri di pagina; assicurati che esistano. I testi/nomi sono a scopo dimostrativo.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Scenario pratico - Funzione scenario

**Parametri e flusso di esecuzione:**

- Tutti gli esempi presuppongono che il libro richiesto sia già aperto, che le pagine richieste siano state ricevute e che il libro sia in fase di modifica per la registrazione. I numeri 1, 2 e 3 sono i numeri di pagina; assicurati che esistano. I testi/nomi sono a scopo dimostrativo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutti gli esempi presuppongono che il libro richiesto sia già aperto, che le pagine richieste siano state ricevute e che il libro sia in fase di modifica per la registrazione. I numeri 1, 2 e 3 sono i numeri di pagina; assicurati che esistano. I testi/nomi sono a scopo dimostrativo.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
